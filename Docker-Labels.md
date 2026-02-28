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
| `sentinel.grace-period` | duration (e.g. `60s`, `5m`) | global setting | Per-container grace period override (max 1 hour) |
| `sentinel.semver-constraint` | semver range (e.g. `^2.0.0`) | _(absent)_ | Restrict tag discovery to a semver range |
| `sentinel.semver` | `minor`, `patch` | _(absent)_ | Restrict updates to minor-only or patch-only |
| `sentinel.cron` | cron expression | _(absent)_ | Per-container update schedule |
| `sentinel.update-delay` | duration (e.g. `3d`, `72h`) | _(absent)_ | Minimum image age before updating |
| `sentinel.include` | regex pattern | _(absent)_ | Only update to tags matching this pattern |
| `sentinel.exclude` | regex pattern | _(absent)_ | Skip tags matching this pattern |
| `sentinel.pull-only` | `true` | _(absent)_ | Pull new images without restarting the container |
| `sentinel.backup` | `true` | _(absent)_ | Retag the old image before updating |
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

## Notes on New Labels

### `sentinel.grace-period`

Overrides the global `SENTINEL_GRACE_PERIOD` setting for a single container. Accepts Go duration strings (e.g. `60s`, `5m`). Maximum allowed value is 1 hour.

### `sentinel.semver-constraint` and `sentinel.semver`

Two ways to restrict which tags Sentinel considers for updates:

- `sentinel.semver-constraint=^2.0.0` — allows any `2.x.x` but blocks `3.0.0+`
- `sentinel.semver=minor` — allows patch and minor bumps within the current major version
- `sentinel.semver=patch` — allows only patch bumps within the current minor version

### `sentinel.update-delay`

Prevents day-zero updates by requiring the new image to be at least the specified age. Useful for waiting until others have tested a new release.

### `sentinel.include` and `sentinel.exclude`

Regex patterns matched against tag names. `sentinel.include` acts as an allowlist (only matching tags are considered). `sentinel.exclude` acts as a blocklist (matching tags are skipped). Both can be used together — include is evaluated first.

### `sentinel.pull-only`

When set, Sentinel pulls new images but does not restart the container. Useful for pre-staging images during a maintenance window.

### `sentinel.backup`

Tags the current image with a backup label before pulling the new one. Backup images are cleaned up after the configurable expiry period.

---

## Docker Compose Example

```yaml
services:
  myapp:
    image: myimage:latest
    labels:
      sentinel.policy: "auto"
      sentinel.grace-period: "60s"
      sentinel.semver: "minor"
      sentinel.update-delay: "3d"
      sentinel.hook.pre-update: "nginx -t"
      sentinel.hook.post-update: "nginx -s reload"
      sentinel.hook.timeout: "60"
      sentinel.depends-on: "db,redis"

  db:
    image: postgres:16
    labels:
      sentinel.policy: "manual"
      sentinel.semver-constraint: "^16.0.0"
      sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backup/pre-update.sql"
      sentinel.hook.timeout: "120"
      sentinel.backup: "true"

  redis:
    image: redis:7
    labels:
      sentinel.policy: "auto"
      sentinel.exclude: ".*-rc.*"
```
