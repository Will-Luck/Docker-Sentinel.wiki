# Swarm Mode

Docker-Sentinel has full support for Docker Swarm. When deployed on a Swarm manager node, Sentinel automatically detects Swarm mode and manages services alongside standalone containers.

![Service Detail](../screenshots/service-detail.png)

## Prerequisites

- **Swarm manager node** -- Sentinel must run on a manager node (not a worker). It uses the manager API to list services, inspect tasks, and trigger updates.
- **Docker socket access** -- the same `/var/run/docker.sock` mount used for standalone containers also provides Swarm API access.
- **No extra configuration** -- Swarm mode is detected automatically. There are no environment variables to enable it.

## How It Works

### Automatic Detection

On startup and during each scan, Sentinel calls the Docker API to check whether the local node is an active Swarm manager with control available. If both conditions are true, Swarm features are enabled. If the node is not part of a Swarm, or is a worker node, Swarm features are silently disabled and Sentinel operates in standalone-only mode.

### Service Discovery

Sentinel enumerates all Swarm services via the Docker API. Each service is treated as a first-class entity, separate from standalone containers. The scan checks each service's image against the registry, just like it does for containers.

### Task Container Filtering

Swarm task containers (the actual running containers spawned by services) are automatically excluded from the standalone container scan. Sentinel identifies them by the `com.docker.swarm.task` label that Docker sets on all task containers. This prevents double-counting -- services are managed through the Swarm API, not by manipulating individual task containers.

## Service Policies

Swarm services use the same three [update policies](Update-Policies) as standalone containers:

| Policy | Behaviour |
|--------|-----------|
| **Auto** | Service is updated automatically via rolling update when a new image is detected |
| **Manual** | Update is queued for approval in the [Pending Updates](Pending-Updates) page |
| **Pinned** | Service is skipped during scans |

### Setting Policies

Policies can be set in the same ways as for containers:

1. **Service labels** -- set `sentinel.policy` on the service spec when creating or updating it:

```bash
docker service create \
  --name nginx \
  --label sentinel.policy=auto \
  --replicas 3 \
  nginx:latest
```

2. **Dashboard** -- change the policy from the service's row on the dashboard or from the service detail page.

3. **REST API** -- use `POST /api/containers/{name}/policy` (services share the same policy endpoint as containers).

The default policy for services without an explicit label is determined by `SENTINEL_DEFAULT_POLICY`, the same setting used for standalone containers.

## Dashboard Integration

### Swarm Services Section

When Swarm mode is active, the dashboard displays a dedicated **Swarm Services** section below the standalone containers. Each service row shows:

| Column | Description |
|--------|-------------|
| **Name** | Service name (clickable, links to the service detail page) |
| **Image** | Image reference with tag |
| **Registry** | Colour-coded source badge (Docker Hub, GHCR, etc.) |
| **Policy** | Current update policy with dropdown to change it |
| **Replicas** | Running/desired count (e.g. `3/3`) |
| **Actions** | Update, rollback, and scale buttons |

Services with available updates show a version arrow indicating the current and available versions (e.g. `1.25.4` to `1.27.0`).

### Expandable Rows

Clicking a service row expands it to show task details. Each task displays the node it is running on, its current state, and the image version it is using. This is useful for verifying that a rolling update has propagated to all replicas.

## Service Detail Page

Clicking a service name navigates to the full service detail page. This page provides:

- **Service overview** -- name, image, registry badge, replica count, creation time
- **Update policy** -- radio cards for auto, manual, and pinned with descriptions
- **Notification preferences** -- per-service override of the global notification mode
- **Task list** -- all running tasks with their node assignment, state, and image version
- **Available versions** -- registry check results showing current and available versions
- **Update history** -- chronological list of all updates for this service with outcomes and durations
- **Action buttons** -- check for updates, update now, scale, rollback

## Scaling

Sentinel can scale services directly from the dashboard or via the REST API.

### Scale Controls

The service detail page and the expanded service row provide scale controls:

- **Scale up/down** -- adjust the replica count
- **Scale to zero** -- set replicas to 0 (Sentinel remembers the previous count so "Scale up" can restore it)

### REST API

```bash
# Scale to 5 replicas
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"replicas": 5}' \
  https://sentinel.example.com/api/services/nginx/scale
```

The maximum replica count is 100 per service.

## Rollback

Sentinel uses Docker's native `ServiceUpdate` API with the `Rollback: "previous"` option. This reverts the service to its previous spec, which Docker Swarm stores automatically after each update.

### How Rollback Works

1. The rollback is triggered from the dashboard or via `POST /api/services/{name}/rollback`
2. Docker Swarm reverts the service spec to the previous version
3. A rolling restart replaces task containers with the previous image
4. The outcome is recorded in the update history

### Rollback Policy

The global **rollback policy** setting (configurable in Settings) also applies to Swarm services. When a service update fails or is rolled back, Sentinel can automatically change the service's policy to prevent the next scan from retrying the same broken update:

| Setting | Behaviour after rollback |
|---------|--------------------------|
| **No change** | Policy stays the same (service may retry the update on next scan) |
| **Switch to manual** | Policy changes to manual, requiring approval before the next update |
| **Switch to pinned** | Policy changes to pinned, preventing any further updates |

### Automatic Rollback

If a rolling update is configured with a rollback policy in the service spec (Docker's native `--rollback-*` flags), Swarm itself may trigger a rollback when tasks fail health checks. Sentinel detects this by polling the service's `UpdateStatus` field and records the outcome as a rollback in the update history.

## Notifications

All [notification events](Notifications) fire for Swarm services just as they do for standalone containers:

- **Update available** -- new image detected for a service
- **Update started** -- rolling update initiated
- **Update succeeded** -- all tasks running the new image
- **Update failed** -- rolling update paused or timed out
- **Rollback succeeded** -- service reverted to previous spec

Per-service notification preferences can be set from the service detail page, overriding the global notification mode.

## REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/services` | List all Swarm services |
| `GET` | `/api/services/{name}/detail` | Service detail with tasks |
| `POST` | `/api/services/{name}/update` | Trigger a rolling update |
| `POST` | `/api/services/{name}/rollback` | Trigger a native Swarm rollback |
| `POST` | `/api/services/{name}/scale` | Scale service replicas |

These endpoints return `400 Bad Request` with `"swarm mode not active"` when Sentinel is not running on a Swarm manager.

## Deploying Sentinel on a Swarm

Sentinel can run as a regular container on a manager node -- it does not need to be deployed as a Swarm service itself. The standard deployment command works:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

If you prefer to run Sentinel as a Swarm service, constrain it to a manager node:

```bash
docker service create \
  --name docker-sentinel \
  --constraint 'node.role==manager' \
  --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock,readonly \
  --mount type=volume,src=sentinel-data,dst=/data \
  --publish 8080:8080 \
  --replicas 1 \
  -l sentinel.self=true \
  willluck/docker-sentinel:latest
```

> **Note:** When running as a Swarm service, set `sentinel.self=true` to prevent Sentinel from attempting to update itself through the Swarm service update flow (self-update uses the standalone container recreate mechanism).

## Limitations

- Sentinel must run on a **manager node**. Worker nodes do not have access to the Swarm management API.
- **Global services** (services using `--mode global` instead of `--replicas`) are listed and monitored, but scaling is not applicable.
- Swarm service updates use Docker's native **rolling update** mechanism. The update order, parallelism, and failure action are controlled by the service's own update config (`--update-parallelism`, `--update-delay`, `--update-failure-action`), not by Sentinel.
- **Snapshots** are not taken for Swarm services the way they are for standalone containers. Instead, Docker Swarm maintains the previous service spec natively, which is what the rollback feature uses.

## See Also

- [Dashboard](Dashboard) -- overview of the dashboard layout including the Swarm section
- [Update Policies](Update-Policies) -- how auto, manual, and pinned policies work
- [Pending Updates](Pending-Updates) -- managing the update queue (includes service updates)
- [REST API](REST-API) -- full endpoint reference including service endpoints
