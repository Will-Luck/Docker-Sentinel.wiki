# Container Labels

Docker-Sentinel uses Docker labels to configure per-container behaviour. Labels are set when creating containers and can be read by Sentinel at runtime.

## Sentinel Labels

### `sentinel.policy`

Sets the [update policy](Update-Policies) for the container.

| Value | Behaviour |
|-------|-----------|
| `auto` | Updates applied automatically when a new image is detected |
| `manual` | Updates queued for approval in the [dashboard](Pending-Updates) |
| `pinned` | Container is never checked or updated |

**Default:** the value of `SENTINEL_DEFAULT_POLICY` (default `manual`) when no label is present.

```bash
# Auto-update this container
docker run -d \
  --label sentinel.policy=auto \
  --name nginx \
  nginx:latest

# Require manual approval
docker run -d \
  --label sentinel.policy=manual \
  --name postgres \
  postgres:16

# Never update
docker run -d \
  --label sentinel.policy=pinned \
  --name redis \
  redis:7.2.4
```

In Docker Compose:

```yaml
services:
  nginx:
    image: nginx:latest
    labels:
      sentinel.policy: auto

  postgres:
    image: postgres:16
    labels:
      sentinel.policy: manual

  redis:
    image: redis:7.2.4
    labels:
      sentinel.policy: pinned
```

The policy can also be overridden from the dashboard or API without changing the label. See [Update Policies](Update-Policies) for details.

### `sentinel.maintenance`

A label managed by Sentinel during the update process. **Do not set this manually.**

| Value | Meaning |
|-------|---------|
| `true` | Container is currently being updated |
| _(absent)_ | Normal operation |

During an update, Sentinel sets `sentinel.maintenance=true` before stopping the container and removes it after the update completes (or after a rollback). This integrates with [Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian) -- when this label is present, Docker-Guardian will not attempt to restart the container, avoiding conflicts during the update window.

### `sentinel.self`

Prevents Sentinel from updating its own container.

| Value | Meaning |
|-------|---------|
| `true` | Sentinel will skip this container during scans |
| _(absent)_ | Sentinel can update itself normally |

```bash
docker run -d \
  --label sentinel.self=true \
  --name docker-sentinel \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

This is useful when you want to manage Sentinel updates manually or via a separate process. Without this label, Sentinel can detect and update its own image.

### `sentinel.depends-on`

Declares dependencies between containers for [dependency-aware updates](Advanced-Features#dependency-aware-updates).

**Format:** comma-separated list of container names.

```bash
# App depends on database
docker run -d \
  --label sentinel.depends-on=postgres \
  --name myapp \
  myapp:latest

# Worker depends on both database and cache
docker run -d \
  --label "sentinel.depends-on=postgres,redis" \
  --name worker \
  worker:latest
```

When dependency-aware updates are enabled (`SENTINEL_DEPS=true`, the default), Sentinel uses topological sorting to ensure dependencies are updated before their dependents. If `postgres` and `myapp` both have updates available, `postgres` will be updated first.

In Docker Compose:

```yaml
services:
  myapp:
    image: myapp:latest
    labels:
      sentinel.depends-on: postgres,redis

  postgres:
    image: postgres:16
    labels:
      sentinel.policy: manual

  redis:
    image: redis:7
    labels:
      sentinel.policy: auto
```

## Compose Labels

Sentinel also reads standard Docker Compose labels for grouping and dependency information.

### `com.docker.compose.project`

Set automatically by Docker Compose. Sentinel uses this label to group containers into stacks on the [dashboard](Dashboard).

Containers sharing the same `com.docker.compose.project` value are displayed together under a collapsible stack header.

### `com.docker.compose.depends_on`

Set automatically by Docker Compose when `depends_on` is used. Sentinel reads this label alongside `sentinel.depends-on` for dependency-aware update ordering.

Format: `service1:condition:restart,service2:condition:restart`

You do not need to set this manually -- Docker Compose manages it. If both `sentinel.depends-on` and `com.docker.compose.depends_on` are present, Sentinel merges both sets of dependencies.

## Combining Multiple Labels

Labels can be combined freely:

```bash
docker run -d \
  --label sentinel.policy=manual \
  --label "sentinel.depends-on=postgres,redis" \
  --name myapp \
  myapp:latest
```

```yaml
services:
  myapp:
    image: myapp:latest
    labels:
      sentinel.policy: manual
      sentinel.depends-on: postgres,redis
```

## Label Summary

| Label | Values | Set By | Description |
|-------|--------|--------|-------------|
| `sentinel.policy` | `auto`, `manual`, `pinned` | User | Update policy for this container |
| `sentinel.maintenance` | `true` | Sentinel | Set during updates (Docker-Guardian integration) |
| `sentinel.self` | `true` | User | Prevents self-update of the Sentinel container |
| `sentinel.depends-on` | Container names (comma-separated) | User | Dependency ordering for updates |
| `com.docker.compose.project` | Project name | Docker Compose | Stack grouping on dashboard |
| `com.docker.compose.depends_on` | Service dependencies | Docker Compose | Dependency ordering (merged with sentinel.depends-on) |

## See Also

- [Update Policies](Update-Policies) -- how policies work in practice
- [Advanced Features](Advanced-Features) -- dependency-aware updates and lifecycle hooks
- [Configuration](Configuration) -- environment variables for default policy and behaviour
