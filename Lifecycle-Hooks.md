# Lifecycle Hooks

Hooks let you run arbitrary commands inside a container immediately before or after Sentinel updates it. Commands execute via `docker exec` as the container's default user.

Enable hooks: set `SENTINEL_HOOKS=true`, or toggle **Settings > Scanning > Enable hooks**.

---

## Phases

| Phase | When | Container | Exit code 75 |
| --- | --- | --- | --- |
| `pre-update` | Before the update begins | Runs in the **old** container | Skips the update (no error logged) |
| `post-update` | After a successful update | Runs in the **new** container | Ignored (logged only) |

---

## Configuration

### 1. Web UI

**Settings > Hooks** — configure hooks per container via the interface.

### 2. Docker Labels

```yaml
labels:
  sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backup/pre-update.sql"
  sentinel.hook.post-update: "redis-cli FLUSHALL"
  sentinel.hook.timeout: "60"
```

| Label | Description |
| --- | --- |
| `sentinel.hook.pre-update` | Command for the pre-update phase |
| `sentinel.hook.post-update` | Command for the post-update phase |
| `sentinel.hook.timeout` | Timeout in seconds (overrides default) |

### 3. API

```
POST /api/hooks/{container}
```

```json
{
  "phase": "pre-update",
  "command": "nginx -s quit && sleep 5",
  "timeout": 30
}
```

---

## Timeout

Default: **30 seconds**. Configurable per hook via the `sentinel.hook.timeout` label or the API.

If a hook exceeds its timeout, Sentinel kills it and treats it as a failure. For `pre-update` failures (other than exit 75), the update is aborted.

---

## Exit Code 75 (Pre-Update Skip)

A `pre-update` hook that exits with code **75** causes Sentinel to skip the update cleanly — no error is recorded and the container is left on its current image.

Use this to implement conditional updates:

| Use case | Example command |
| --- | --- |
| Skip outside business hours | `test $(date +%H) -ge 9 && test $(date +%H) -lt 17 \|\| exit 75` |
| Skip at weekends | `test $(date +%u) -le 5 \|\| exit 75` |
| Skip without a maintenance flag | `test -f /tmp/maintenance-window \|\| exit 75` |

---

## Label Persistence

Setting `SENTINEL_HOOKS_WRITE_LABELS=true` causes Sentinel to write hook configuration (set via UI or API) back to the container as Docker labels.

Without this, hooks stored in BoltDB are lost when the container is recreated (e.g. `docker compose up -d`). With it, hooks survive recreation because they are re-read from labels on next scan.

---

## Examples

```yaml
# Database backup before update
sentinel.hook.pre-update: "mysqldump -u root mydb > /backup/pre-update.sql"

# PostgreSQL dump before update
sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backup/pre-update.sql"

# Flush cache after update
sentinel.hook.post-update: "redis-cli FLUSHALL"

# Cache warming after update
sentinel.hook.post-update: "curl -s http://localhost/warmup"

# Graceful shutdown before update
sentinel.hook.pre-update: "nginx -s quit && sleep 5"

# Skip update at weekends
sentinel.hook.pre-update: "test $(date +%u) -le 5 || exit 75"
```
