# Lifecycle Hooks

Hooks execute commands inside containers before or after an update. Commands run via `docker exec` as the container's default user.

Common uses: database backups, config validation, cache warming, conditional update skipping.

**Prerequisite:** Set `SENTINEL_HOOKS=true` or enable **Settings > Scanning > Enable hooks** in the web UI.

---

## Hook Phases

| Phase | Runs when | Target container | Can abort update |
| --- | --- | --- | --- |
| `pre-update` | After snapshot, before stopping the old container | Old (running) container | Yes |
| `post-update` | After the new container passes validation | New container | No |

---

## Update Lifecycle

The full update sequence, showing where hooks and Guardian integration fit:

```
1. Inspect + snapshot old container
2. Set sentinel.maintenance=true
3. Run pre-update hook (if configured)
     Exit 0  -> continue
     Exit 75 -> skip update, clear maintenance, stop
     Other   -> abort update, clear maintenance, stop
4. Retag current image as backup (if image_backup enabled)
5. Pull new image
6. Stop old container
7. Remove old container
8. Create new container (with sentinel.maintenance=true)
9. Start new container
10. Wait grace period
11. Validate (running, not restarting, healthcheck passes)
      Fail -> rollback to snapshot
12. Run post-update hook (if configured)
      Failure is logged but does not trigger rollback
13. Finalise: recreate without sentinel.maintenance label
14. Clear maintenance flag in store
15. Record success, send notification
16. Compose file sync (if enabled)
17. Restart dependents (if dependency-aware)
18. Clean up old image (if image cleanup enabled)
```

---

## Configuration

### Via Docker Labels

The simplest way. Labels travel with the container and survive Sentinel restarts.

```yaml
services:
  postgres:
    image: postgres:16
    labels:
      sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backups/pre-update.sql"
      sentinel.hook.post-update: "pg_restore -U postgres -d mydb /backups/pre-update.sql"
      sentinel.hook.timeout: "120"
```

| Label | Description | Default |
| --- | --- | --- |
| `sentinel.hook.pre-update` | Shell command for pre-update phase | _(none)_ |
| `sentinel.hook.post-update` | Shell command for post-update phase | _(none)_ |
| `sentinel.hook.timeout` | Timeout in seconds for both hooks | `30` |

Commands are executed as `/bin/sh -c "<your command>"` inside the container.

### Via Web UI

Navigate to **Container Detail > Hooks** or **Settings > Hooks** to create, edit, test, and delete hooks per container. Hooks created in the UI are stored in BoltDB.

### Via API

```
POST /api/hooks/{container}
```

```json
{
  "phase": "pre-update",
  "command": "pg_dump -U postgres mydb > /backups/dump.sql",
  "timeout": 120
}
```

```
DELETE /api/hooks/{container}/{phase}
```

---

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success. Proceed with update. |
| `75` | Skip. Abort update cleanly, no error recorded. Pre-update only. |
| Any other | Failure. Abort update with error logged. |

Exit code 75 (EX_TEMPFAIL from sysexits.h) is treated as a deliberate skip signal. Use it for conditional updates where the container should not be updated right now but the situation is not an error.

In post-update hooks, exit code 75 has no special meaning. Non-zero exit codes in post-update hooks are logged as warnings but do not trigger a rollback (the update has already succeeded).

---

## Timeout

Default: **30 seconds**. Override per container with `sentinel.hook.timeout` or via the UI.

If a hook exceeds its timeout, Sentinel kills the exec process and aborts the update (pre-update) or logs a warning (post-update).

---

## Label Persistence

When `SENTINEL_HOOKS_WRITE_LABELS=true`, hooks stored in BoltDB (created via UI or API) are written back to the container as Docker labels during recreation. This means hooks survive `docker compose up -d` or manual container recreation, because Sentinel reads them from labels on the next scan.

Without this setting, hooks exist only in BoltDB and are not visible to other tools that inspect container labels.

---

## Docker-Guardian Integration

[Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian) is a container health monitor that restarts unhealthy containers. During updates, Sentinel sets `sentinel.maintenance=true` on the container to prevent Guardian from interfering.

### How it works

1. Before stopping the old container, Sentinel sets `sentinel.maintenance=true` in its internal store.
2. The new container is created with `sentinel.maintenance=true` in its labels.
3. Guardian checks for this label and skips containers that have it set to `"true"`.
4. After the update succeeds and validates, Sentinel removes the label by recreating the container one final time (the "finalise" step).
5. The maintenance flag is cleared in the store.

### Failure scenarios

| Stage | Maintenance label state | Outcome |
| --- | --- | --- |
| Pull fails | Cleared automatically | Guardian resumes monitoring |
| Create/start fails | Rollback triggered, then cleared | Guardian resumes after rollback |
| Validation fails | Rollback triggered, then cleared | Guardian resumes after rollback |
| Finalise fails at create/start | Rollback triggered, then cleared | Guardian resumes after rollback |
| Finalise fails at stop/inspect | Label may remain on container | Logged as warning; maintenance flag cleared in store |

If a finalise failure leaves the label on the container, Guardian will continue to skip it until the container is manually recreated or the next successful update removes it.

---

## Rollback Behaviour

When an update fails validation or the new container fails to start, Sentinel rolls back automatically:

1. Stop and remove the failed new container
2. Recreate the old container from the pre-update snapshot
3. Start the old container
4. Clear the maintenance flag
5. Optionally change the container's policy (if `SENTINEL_ROLLBACK_POLICY` is set to `manual` or `pinned`) to prevent the next scan from retrying the same broken update

---

## Examples

**Database backup before update:**

```yaml
sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backups/pre-update.sql"
sentinel.hook.timeout: "120"
```

**Config validation (nginx):**

```yaml
sentinel.hook.pre-update: "nginx -t"
```

**Conditional skip if busy:**

```yaml
sentinel.hook.pre-update: "sh -c 'if [ -f /tmp/busy ]; then exit 75; fi'"
```

**Skip unless during business hours:**

```yaml
sentinel.hook.pre-update: "sh -c 'H=$(date +%H); [ $H -ge 9 ] && [ $H -lt 17 ] || exit 75'"
```

**Post-update health verification:**

```yaml
sentinel.hook.post-update: "curl -sf http://localhost/health || exit 1"
```

**Cache warming after update:**

```yaml
sentinel.hook.post-update: "curl -sf http://localhost/api/warmup"
```

**Docker Compose with full hook setup:**

```yaml
services:
  api:
    image: ghcr.io/myorg/api:2.0.0
    labels:
      sentinel.policy: "auto"
      sentinel.hook.pre-update: "curl -sf http://localhost/ready || exit 75"
      sentinel.hook.post-update: "curl -sf http://localhost/health"
      sentinel.hook.timeout: "60"
      sentinel.grace-period: "15s"

  db:
    image: postgres:16
    labels:
      sentinel.policy: "manual"
      sentinel.hook.pre-update: "pg_dump -U postgres appdb > /backups/pre-update.sql"
      sentinel.hook.timeout: "180"
```

**Docker run with hooks:**

```bash
docker run -d \
  --name api \
  --label sentinel.policy=auto \
  --label "sentinel.hook.pre-update=curl -sf http://localhost/ready || exit 75" \
  --label "sentinel.hook.post-update=curl -sf http://localhost/health" \
  --label sentinel.hook.timeout=60 \
  --label sentinel.grace-period=15s \
  ghcr.io/myorg/api:2.0.0
```
