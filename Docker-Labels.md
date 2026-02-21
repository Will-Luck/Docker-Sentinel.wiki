# Docker Labels

Sentinel reads and writes Docker labels to configure per-container behaviour. Labels are set at container creation time and are the primary source of truth for update policy.

---

## Sentinel Labels

| Label | Values | Default | Purpose |
| --- | --- | --- | --- |
| `sentinel.policy` | `auto`, `manual`, `pinned` | `manual` | Container update policy |
| `sentinel.self` | `true` | _(absent)_ | Marks the Sentinel container itself — prevents self-update |
| `sentinel.maintenance` | `true` | _(absent)_ | Set during updates; read by Docker-Guardian to skip the container |
| `sentinel.helper` | `true` | _(absent)_ | Marks ephemeral helper containers during self-update |
| `sentinel.depends-on` | comma-separated names | _(absent)_ | Container dependencies for ordered updates |
| `sentinel.hook.pre-update` | shell command | _(absent)_ | Command run inside the container before update |
| `sentinel.hook.post-update` | shell command | _(absent)_ | Command run inside the new container after update |
| `sentinel.hook.timeout` | integer (seconds) | `30` | Timeout for hook commands |

---

## Standard Labels Read by Sentinel

| Label | Purpose |
| --- | --- |
| `com.docker.compose.project` | Groups containers into stacks on the dashboard |
| `com.docker.swarm.task` | Filters Swarm task containers from the standalone container list |
| `org.opencontainers.image.version` | Resolves the actual version behind mutable tags like `:latest` |

---

## Policy Details

| Value | Behaviour |
| --- | --- |
| `auto` | Updates applied immediately when a new image is detected |
| `manual` | Updates queued for approval in the dashboard |
| `pinned` | Container is never checked or updated |

The default for unlabelled containers is controlled by `SENTINEL_DEFAULT_POLICY` (default: `manual`).

---

## Notes on Specific Labels

### `sentinel.maintenance`

Managed automatically by Sentinel — do not set it manually. Applied before a container is stopped for update and removed after the update completes or after rollback. [Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian) reads this label to avoid restarting containers mid-update.

### `sentinel.self`

Must be present on the Sentinel container itself when self-update via the dashboard is in use. Without it, Sentinel treats its own container as a normal update target and applies the configured policy.

### `sentinel.hook.pre-update`

A pre-update hook exiting with code `75` signals Sentinel to skip the update for that container without treating it as an error. Any other non-zero exit code aborts the update. Hooks require `SENTINEL_HOOKS=true`.

If `SENTINEL_HOOKS_WRITE_LABELS=true`, hook configuration stored in the database is written back to the container labels when recreating it, so hooks survive updates without re-specifying them.

---

## Docker Compose Example

```yaml
services:
  myapp:
    image: myimage:latest
    labels:
      sentinel.policy: "auto"
      sentinel.hook.pre-update: "nginx -t"
      sentinel.hook.post-update: "nginx -s reload"
      sentinel.hook.timeout: "60"
      sentinel.depends-on: "db,redis"

  db:
    image: postgres:16
    labels:
      sentinel.policy: "manual"
      sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backup/pre-update.sql"
      sentinel.hook.timeout: "120"

  redis:
    image: redis:7
    labels:
      sentinel.policy: "auto"
```
