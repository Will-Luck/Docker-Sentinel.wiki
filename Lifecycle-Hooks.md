# Lifecycle Hooks

Hooks run commands inside a container before or after Sentinel updates it. Commands run via `docker exec` as the container's default user, so the container needs a shell and any tools the command uses (for example `curl` or `wget`).

Common uses: database backups, config validation, cache warming, conditional update skipping.

**Prerequisite:** Set `SENTINEL_HOOKS=true`, or turn on **Settings > Scanning > Lifecycle Hooks > Lifecycle hooks** in the web UI (the Lifecycle Hooks section is shown after **Show Advanced**). Once a toggle has been saved in the web UI, the saved value overrides the environment variable, including after restarts.

Hooks run for standalone containers that Sentinel updates through its own Docker connection. They do not run for Swarm services. For containers on cluster agents, the server sends its hooks setting and the hooks with the update request; see [Cluster Mode](Cluster-Mode#lifecycle-hooks-on-agents).

---

## Hook Phases

| Phase | Runs when | Target container | Can abort update |
| --- | --- | --- | --- |
| `pre-update` | After the snapshot, before the image backup and pull | Old (running) container | Yes |
| `post-update` | After the new container passes validation | New container | No |

The post-update hook runs in the container that stays, after the step that removes the maintenance label, so anything it changes inside the container is kept. Hooks declared as image labels run too.

---

## Update Lifecycle

The full update sequence, showing where hooks and Guardian integration fit:

```
1. Inspect + snapshot old container
2. Set sentinel.maintenance=true
3. Run pre-update hook (if configured)
     Exit 0  -> continue
     Exit 75 -> skip update, clear maintenance, stop
     Other exit code, exec error or timeout
             -> abort update, clear maintenance, record the update
                as failed, send update_failed, stop
4. Retag current image as backup (if image_backup enabled)
5. Pull new image
6. Rename old container to <name>-sentinel-old; create new container
   under the real name while the old one still runs (with
   sentinel.maintenance=true, plus hook labels if
   SENTINEL_HOOKS_WRITE_LABELS is on)
7. Stop old container, start new container
8. Wait grace period
9. Validate (running, not restarting, healthcheck passes; the wait
   follows the container's healthcheck)
      Fail -> remove new container, old one gets its name back and
              starts again (rollback to snapshot)
   Pass -> remove old container
10. Finalise: recreate without sentinel.maintenance label
11. Run post-update hook (if configured), in the container that stays
      Failure is logged but does not trigger rollback
12. Clear maintenance flag in store
13. Record success, send notification
14. Compose file sync (if enabled)
15. Restart dependents (if dependency-aware)
16. Clean up old image (if image cleanup enabled)
```

An aborted pre-update is recorded as a failed update in the container's update history and sends the `update_failed` [notification](Notifications), as a failed validation does. Nothing has been changed yet, so there is nothing to roll back. The `update_started` notification has already been sent by the time the hook runs, so a skip with exit 75 is not followed by any other notification and leaves no history record.

---

## Configuration

Hooks come from Docker labels or the REST API. There is no hook editor in the web UI; its Lifecycle Hooks section only has the **Lifecycle hooks** and **Write hook labels** toggles.

Each phase is resolved on its own. A hook saved through the API for that container and phase wins; otherwise the container's label for that phase is used. You can mix them, for example an API pre-update hook with a label post-update hook.

### Via Docker Labels

The simplest way. Labels travel with the container and survive Sentinel restarts.

```yaml
services:
  postgres:
    image: postgres:16
    labels:
      sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backups/pre-update.sql"
      sentinel.hook.post-update: "pg_isready -U postgres"
      sentinel.hook.timeout: "120"
```

| Label | Description | Default |
| --- | --- | --- |
| `sentinel.hook.pre-update` | Shell command for pre-update phase | _(none)_ |
| `sentinel.hook.post-update` | Shell command for post-update phase | _(none)_ |
| `sentinel.hook.timeout` | Timeout in whole seconds, shared by both label hooks | `30` |

Commands are executed as `/bin/sh -c "<your command>"` inside the container, so you do not need your own `sh -c` wrapper. Pre-update hooks read the labels of the running (old) container; post-update hooks read the labels of the new container.

**Docker Compose notes:**

- In the list form of `labels:`, every hook label needs `key=value`. A bare `- sentinel.hook.pre-update` creates a label with an empty value, which runs nothing; Sentinel logs a warning when it sees one.

  ```yaml
  labels:
    - "sentinel.hook.pre-update=wget -qO- https://api.example.com/notify"
  ```

- Compose interpolates `$` in label values. Write `$$` wherever the shell inside the container should see a literal `$`, for example `$$HOSTNAME` or `$$(date +%H)`. A single `$VAR` is replaced by Compose (with an empty string if unset) before Sentinel ever sees the label.
- With `docker run --label`, put the whole argument in single quotes so the host shell leaves `$` alone.

To check what Sentinel will read, run `docker inspect --format '{{json .Config.Labels}}' <container>`.

### Via API

```
POST /api/hooks/{container}
```

`{container}` is the container name without the leading `/`. `command` takes either form:

- A string, run as `/bin/sh -c "<string>"` like a label:

  ```json
  {
    "phase": "pre-update",
    "command": "pg_dump -U postgres mydb > /backups/dump.sql",
    "timeout": 120
  }
  ```

- An array of arguments, run as given without a shell:

  ```json
  {
    "phase": "post-update",
    "command": ["/usr/bin/curl", "-sf", "http://localhost/health"]
  }
  ```

An empty string or an empty array is rejected with `400`. `timeout` is in seconds and defaults to 30. Saving a hook for a phase replaces any earlier one for that phase.

```
GET /api/hooks/{container}
DELETE /api/hooks/{container}/{phase}
```

`GET` lists the hooks saved through the API (not label hooks). API-saved hooks are stored in Sentinel's database (BoltDB) and stay until deleted. See [REST API Reference](REST-API-Reference#hooks).

---

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success. Proceed with update. |
| `75` | Skip. Abort update cleanly: no history record and no `update_failed` notification. Pre-update only. |
| Any other | Failure. Abort the update, record it as failed in the update history and send the `update_failed` notification. An exec error or a timeout counts as a failure too. |

Exit code 75 (EX_TEMPFAIL from sysexits.h) is treated as a deliberate skip signal. Use it for conditional updates where the container should not be updated right now but the situation is not an error.

In post-update hooks, exit code 75 has no special meaning. Non-zero exit codes in post-update hooks are logged as warnings but do not trigger a rollback (the update has already succeeded).

The command's output is written to Sentinel's log, so avoid printing secrets.

---

## Timeout

Default: **30 seconds**. Override it with the `sentinel.hook.timeout` label (whole seconds, shared by both label hooks) or with `timeout` per hook in the API. An invalid label value such as `2m` logs a warning and the default is used.

When a hook runs past its timeout, Sentinel stops waiting and treats the hook as failed: a pre-update hook aborts the update, and a post-update hook logs a warning. Sentinel cannot kill the command; it may keep running inside the container until it finishes. If that matters, limit the command itself, for example with `timeout 100 <command>` where the image provides `timeout`.

---

## Label Persistence

When `SENTINEL_HOOKS_WRITE_LABELS=true` (or **Write hook labels** is on in the same settings section), Sentinel copies a container's API-saved hooks onto the new container it creates during an update, as `sentinel.hook.*` labels. The finalise step keeps them, so `docker inspect` and other tools see them, and they travel with the container's configuration. This setting only writes labels; running hooks still needs `SENTINEL_HOOKS`.

How the labels are written:

- A string command (stored as `/bin/sh -c "<string>"`) becomes the label value unchanged. An array command is written as a shell-quoted command line that `/bin/sh -c` runs as the same arguments.
- A saved hook replaces a different label for the same phase.
- `sentinel.hook.timeout` is set to the longest saved timeout, and left out when that is the default 30 seconds unless it replaces an existing timeout label. If the other phase still comes from a label, the existing timeout label is left alone because that hook uses it.
- Nothing is written during a rollback; the old container is restored from its snapshot.

Things to know:

- `docker compose up -d` recreates the container from the compose file, so written labels disappear. API-saved hooks still run, because Sentinel reads them from its database.
- Deleting a hook through the API does not remove a label that was already written, and that label then defines the hook. Recreate the container from its compose file or `docker run` command to drop it.

Without this setting, API-saved hooks exist only in Sentinel's database and are not visible to other tools that inspect container labels.

---

## Troubleshooting

Sentinel logs every hook decision during an update:

| Message | Level | Meaning |
| --- | --- | --- |
| `running lifecycle hook` | Info | A hook is about to run. Shows `phase` and `source` (`label` or `store`) |
| `lifecycle hook completed` | Info | The hook finished. Shows the exit code and output |
| `no lifecycle hooks configured` | Debug | No API-saved hook and no usable label for that phase |
| `hook label is set but has no command ...` | Warn | The label value is empty, usually the Compose list form without `=value` |
| `invalid hook timeout label ...` | Warn | `sentinel.hook.timeout` is not a whole number of seconds; 30 is used |
| `lifecycle hook timed out ...` | Warn | The hook ran past its timeout |
| `pre-update hook failed, aborting update` | Warn | A pre-update failure stopped the update |

If none of these appear during an update, check that hooks are turned on (see the prerequisite) and that the container is updated through Sentinel's own Docker connection.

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
| Pre-update hook fails or exits 75 | Never set on the container; store flag cleared | Guardian keeps monitoring the old container |
| Pull fails | Cleared automatically | Guardian resumes monitoring |
| Create/start fails | Rollback triggered, then cleared | Guardian resumes after rollback |
| Validation fails | Rollback triggered, then cleared | Guardian resumes after rollback |
| Finalise fails at create/start | Rollback triggered, then cleared | Guardian resumes after rollback |
| Finalise fails at stop/inspect | Label may remain on container | Logged as warning; maintenance flag cleared in store |

If a finalise failure leaves the label on the container, Guardian will continue to skip it until the container is manually recreated or the next successful update removes it.

---

## Rollback Behaviour

When an update fails validation or the new container fails to start, Sentinel rolls back automatically:

1. Remove the failed new container (if the daemon will not remove it, it is renamed `<name>-sentinel-failed` with its restart policy off and removed later)
2. Give the old container its name back (it is kept under `<name>-sentinel-old` until the new one validates)
3. Start the old container
4. Clear the maintenance flag
5. Optionally change the container's policy (if `SENTINEL_ROLLBACK_POLICY` is set to `manual` or `pinned`) to prevent the next scan from retrying the same broken update

---

## Examples

The YAML examples are Compose labels, so a literal `$` is written as `$$`.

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
sentinel.hook.pre-update: "if [ -f /tmp/busy ]; then exit 75; fi"
```

**Skip unless during business hours:**

```yaml
sentinel.hook.pre-update: "H=$$(date +%H); [ $$H -ge 9 ] && [ $$H -lt 17 ] || exit 75"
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
