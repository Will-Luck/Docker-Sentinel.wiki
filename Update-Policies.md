# Update Policies

Docker-Sentinel uses three update policies to control how each container is handled when a new image version is detected. Every container has exactly one policy at any time.

## The Three Policies

### Auto

Containers with the `auto` policy are updated automatically as soon as Sentinel detects a new image version. No human approval is required.

**What happens during a scan:**
1. Sentinel checks the registry for a newer digest or semver tag
2. If an update is available, the [update lifecycle](#update-lifecycle) begins immediately
3. A pre-update snapshot is taken, the container is recreated with the new image, and a health check validates the result
4. If the health check fails, Sentinel automatically rolls back to the snapshot

**Best for:** stable, well-tested upstream images where you trust the release process (e.g. Nginx, Redis, Traefik).

### Manual

Containers with the `manual` policy have their updates queued for human approval. The update is detected and displayed on the [Pending Updates](Pending-Updates) page, but nothing happens until someone approves it.

**What happens during a scan:**
1. Sentinel checks the registry for a newer digest or semver tag
2. If an update is available, it is added to the approval queue
3. A notification is sent (if configured)
4. The update waits until an admin or operator approves, rejects, or ignores it from the dashboard or API

**Best for:** business-critical services, databases, or anything where you want to review release notes before updating.

### Pinned

Containers with the `pinned` policy are never checked for updates. Sentinel completely skips them during scans.

**Best for:** containers locked to a specific version for compatibility reasons, or containers whose updates are managed by an external process.

## Setting Policies

There are four ways to set a container's update policy.

### 1. Docker Labels

Set the policy when creating a container using the `sentinel.policy` label:

```bash
# Auto-update
docker run -d --label sentinel.policy=auto --name nginx nginx:latest

# Manual approval required
docker run -d --label sentinel.policy=manual --name postgres postgres:16

# Never update
docker run -d --label sentinel.policy=pinned --name redis redis:7.2.4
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
```

### 2. Dashboard (Per-Container)

Change a container's policy from the web dashboard without modifying its Docker labels:

1. Navigate to the dashboard
2. Click on the container to expand its detail panel
3. Select the desired policy from the **Update Policy** dropdown
4. The change takes effect immediately

Dashboard overrides take priority over the Docker label. To revert to the label-defined policy, use the API endpoint `DELETE /api/containers/{name}/policy`.

### 3. Bulk Actions

Change policies for multiple containers at once:

1. Select containers using the checkboxes on the dashboard
2. Click **Bulk Actions** in the header
3. Choose **Set Policy**
4. Select the new policy and confirm

### 4. REST API

```bash
# Set policy via API
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"policy": "auto"}' \
  https://sentinel.example.com/api/containers/nginx/policy

# Remove override (fall back to label)
curl -X DELETE -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/containers/nginx/policy

# Bulk policy change
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"containers": ["nginx", "redis"], "policy": "auto", "confirm": true}' \
  https://sentinel.example.com/api/bulk/policy
```

## Default Policy

Containers without an explicit `sentinel.policy` label use the default policy. The default is `manual` unless overridden.

**Set via environment variable:**

```bash
-e SENTINEL_DEFAULT_POLICY=manual   # or auto, or pinned
```

**Set via the web UI:**

Navigate to **Settings > Scanning** and change the **Default Policy** dropdown. This change takes effect immediately and persists across restarts.

## `:latest` Tag Behaviour

Containers using the `:latest` tag have a special behaviour controlled by the `SENTINEL_LATEST_AUTO_UPDATE` setting (default: `true`).

When enabled (`true`):
- `:latest`-tagged containers are automatically updated when a new digest is detected, **regardless of their policy setting**
- This is because `:latest` is a mutable tag -- the intent of using `:latest` is typically to always run the newest version

When disabled (`false`):
- `:latest`-tagged containers follow their assigned policy like any other container
- Manual-policy containers with `:latest` will queue updates for approval

Toggle this setting from **Settings > Scanning** or via the API (`POST /api/settings/latest-auto-update`).

## Update Lifecycle

When an update proceeds (either automatically for `auto` policy, or after approval for `manual` policy), the following lifecycle occurs:

1. **Scan** -- Sentinel detects a new image version via registry check
2. **Queue** -- `auto` policy containers proceed immediately; `manual` policy containers wait for approval
3. **Snapshot** -- current container configuration is captured via `docker inspect` and stored in BoltDB
4. **Maintenance** -- `sentinel.maintenance=true` label is set on the container (integrates with [Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian))
5. **Update** -- new image is pulled, old container is stopped and removed, new container is created with identical configuration
6. **Validate** -- Sentinel waits for the grace period, then checks that the container is still running
7. **Finalise** -- on success: maintenance label is removed, update is logged, notification is sent. On failure: container is rolled back from the snapshot and a failure notification is sent

See [Pending Updates](Pending-Updates) for details on the manual approval workflow.

## Policy Recommendations

| Scenario | Recommended Policy |
|----------|-------------------|
| Stable reverse proxies (Nginx, Traefik, Caddy) | `auto` |
| Media servers, utility containers | `auto` |
| Databases (PostgreSQL, MariaDB, Redis) | `manual` |
| Business-critical applications | `manual` |
| Containers with known version pinning requirements | `pinned` |
| Containers managed by external CI/CD | `pinned` |

## See Also

- [Container Labels](Container-Labels) -- all `sentinel.*` labels
- [Pending Updates](Pending-Updates) -- the manual approval queue
- [Advanced Features](Advanced-Features) -- dependency-aware update ordering
