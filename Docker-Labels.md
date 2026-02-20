# Docker Labels

Sentinel reads Docker labels to configure per-container behaviour. Labels are set at container creation time.

## Label Reference

| Label | Values | Default | Description |
| ----- | ------ | ------- | ----------- |
| `sentinel.policy` | `auto`, `manual`, `pinned` | `manual` | Per-container update policy |
| `sentinel.maintenance` | `true` | _(absent)_ | Set by Sentinel during updates; read by Docker-Guardian to skip the container |
| `sentinel.self` | `true` | _(absent)_ | Prevents Sentinel from updating its own container |
| `sentinel.depends-on` | comma-separated names | _(absent)_ | Container dependencies for ordered updates |
| `sentinel.hook.pre-update` | shell command | _(absent)_ | Command run inside the container before update |
| `sentinel.hook.post-update` | shell command | _(absent)_ | Command run inside the new container after update |
| `sentinel.hook.timeout` | integer (seconds) | `30` | Timeout for hook commands |

## Policy

Controls when Sentinel applies updates.

| Value | Behaviour |
| ----- | --------- |
| `auto` | Updates applied automatically when a new image is detected |
| `manual` | Updates queued for approval in the dashboard |
| `pinned` | Container is never checked or updated |

```bash
docker run --label sentinel.policy=auto nginx:latest
```

The default for unlabelled containers is set by `SENTINEL_DEFAULT_POLICY` (default `manual`).

## Maintenance

`sentinel.maintenance` is managed by Sentinel automatically — do not set it manually. It is applied before a container is stopped for update and removed after the update completes (or after rollback). [Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian) reads this label to avoid restarting containers mid-update.

## Self-Update Prevention

```bash
docker run -d \
  --name docker-sentinel \
  --label sentinel.self=true \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

Without this label, Sentinel detects and updates its own image according to its assigned policy.

## Dependencies

Declares update ordering. When `SENTINEL_DEPS=true` (default), Sentinel topologically sorts containers so dependencies are updated before their dependents.

```bash
# Single dependency
docker run --label sentinel.depends-on=postgres --name myapp myapp:latest

# Multiple dependencies
docker run --label "sentinel.depends-on=postgres,redis" --name worker worker:latest
```

`com.docker.compose.depends_on` is also parsed automatically. Sentinel merges both sources — you do not need to duplicate Compose dependency declarations.

## Lifecycle Hooks

Hooks require `SENTINEL_HOOKS=true`. Commands are executed inside the container via `docker exec` using `/bin/sh -c`.

```bash
docker run -d \
  --name postgres \
  --label "sentinel.hook.pre-update=pg_dump -U postgres mydb > /backup/pre-update.sql" \
  --label sentinel.hook.timeout=60 \
  postgres:16
```

A pre-update hook exiting with code `75` signals Sentinel to skip the update for that container without treating it as an error. Any other non-zero exit code aborts the update.

### Compose Example

```yaml
services:
  postgres:
    image: postgres:16
    labels:
      sentinel.policy: manual
      sentinel.depends-on: ""
      sentinel.hook.pre-update: "pg_dump -U postgres mydb > /backup/pre-update.sql"
      sentinel.hook.post-update: "psql -U postgres -c 'SELECT 1'"
      sentinel.hook.timeout: "60"

  myapp:
    image: myapp:latest
    labels:
      sentinel.policy: auto
      sentinel.depends-on: postgres
```

If `SENTINEL_HOOKS_WRITE_LABELS=true`, Sentinel writes hook configuration stored in the database back to the container labels when recreating it, so hooks survive updates without needing to re-specify them.
