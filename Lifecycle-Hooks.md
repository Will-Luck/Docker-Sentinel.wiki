# Lifecycle Hooks

Hooks execute arbitrary commands inside containers before or after an update. Commands run via `docker exec` as the container's default user.

Common uses: database backups, cache warming, config validation, graceful shutdown.

**Enable hooks:** set `SENTINEL_HOOKS=true`, or toggle **Settings > Scanning > Enable hooks**.

---

## Phases

| Phase         | When                              | Container          | Exit code 75                               |
| ------------- | --------------------------------- | ------------------ | ------------------------------------------ |
| `pre-update`  | Before stopping the old container | Old container      | Skips the update cleanly — no error logged |
| `post-update` | After starting the new container  | New container      | Ignored (logged only)                      |

---

## Configuration

### Docker Labels

```yaml
services:
  nginx:
    image: nginx:latest
    labels:
      sentinel.hook.pre-update: "nginx -t"
      sentinel.hook.post-update: "nginx -s reload"
      sentinel.hook.timeout: "60"
```

| Label                        | Description                            |
| ---------------------------- | -------------------------------------- |
| `sentinel.hook.pre-update`   | Command for the pre-update phase       |
| `sentinel.hook.post-update`  | Command for the post-update phase      |
| `sentinel.hook.timeout`      | Timeout in seconds (overrides default) |

### Web UI

**Settings > Hooks** — create, edit, test, and delete hooks per container. Hooks can also be configured from the container detail page.

### API

```
POST /api/hooks/{container}
```

```json
{
  "phase": "pre-update",
  "command": "nginx -t",
  "timeout": 30
}
```

---

## Exit Codes

| Code      | Meaning                            |
| --------- | ---------------------------------- |
| `0`       | Success — proceed with update      |
| `75`      | Skip — abort update without error  |
| Any other | Failure — abort update with error  |

Exit code 75 is useful for conditional updates. A `pre-update` hook can check whether conditions are met and return 75 to skip the update cleanly if they are not.

---

## Timeout

Default: **30 seconds**. Configurable per container via the `sentinel.hook.timeout` label or the UI.

If a hook exceeds its timeout, Sentinel kills it and aborts the update.

---

## Label Persistence

When `SENTINEL_HOOKS_WRITE_LABELS=true`, hooks created via the UI or API are written back to the container as Docker labels. This makes hooks survive container recreation (e.g. `docker compose up -d`), because they are re-read from labels on the next scan.

Without this, hooks stored in BoltDB are lost when the container is recreated.

---

## Examples

**Database backup before update:**

```yaml
sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backups/pre-update.sql"
sentinel.hook.timeout: "120"
```

**Config validation:**

```yaml
sentinel.hook.pre-update: "nginx -t"
```

**Conditional update — skip if busy:**

```yaml
sentinel.hook.pre-update: "sh -c 'if [ $(cat /tmp/busy) = 1 ]; then exit 75; fi'"
```

**Skip outside business hours:**

```yaml
sentinel.hook.pre-update: "test $(date +%H) -ge 9 && test $(date +%H) -lt 17 || exit 75"
```

**Post-update health check:**

```yaml
sentinel.hook.post-update: "curl -sf http://localhost/health || exit 1"
```

**Cache warming after update:**

```yaml
sentinel.hook.post-update: "curl -s http://localhost/warmup"
```
