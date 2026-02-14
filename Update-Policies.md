# Update Policies

Docker-Sentinel supports three update policies that control how containers are updated when new image versions are available.

## Policy Types

| Policy | Behaviour | Use Case |
|--------|-----------|----------|
| `auto` | Immediate automatic update | Production services with confidence in upstream stability |
| `manual` | Queue for approval | Services requiring validation before update |
| `pinned` | Never update | Containers locked to specific versions |

## Setting Policies

### Via Docker Labels

Set the policy when creating or updating a container:

```bash
docker run -d \
  --label sentinel.policy=manual \
  --name myapp \
  nginx:latest
```

### Via Dashboard

Override the policy from the web UI without modifying container labels:

1. Navigate to the dashboard
2. Expand the container accordion panel
3. Select the desired policy from the dropdown
4. Changes take effect immediately

### Bulk Policy Changes

Change policies for multiple containers at once:

1. Use the checkboxes to select containers
2. Click "Bulk Actions" in the dashboard header
3. Choose "Set Policy"
4. Select the new policy and confirm

## Default Policy

Containers without an explicit `sentinel.policy` label use the default policy. Configure this via the `SENTINEL_DEFAULT_POLICY` environment variable (default: `manual`).

```yaml
environment:
  - SENTINEL_DEFAULT_POLICY=manual
```

## Special Labels

### Self-Protection

The `sentinel.self` label prevents Sentinel from updating itself:

```bash
docker run -d \
  --label sentinel.self=true \
  --name docker-sentinel \
  ghcr.io/gitealn/docker-sentinel:latest
```

### Maintenance Label

During updates, Sentinel sets `sentinel.maintenance=true` on the container being updated. This integrates with Docker-Guardian to prevent health-check restarts during the update window. The label is automatically removed after the update completes or rolls back.

## Update Lifecycle

When an update is available, the following lifecycle occurs:

1. **Scan** — Sentinel detects a new image version
2. **Check** — Policy determines if update proceeds automatically or queues
3. **Queue** — Manual policy containers appear in the update queue
4. **Snapshot** — Current container configuration is saved to BoltDB
5. **Maintenance label** — `sentinel.maintenance=true` is set
6. **Update** — Old container is stopped and removed, new container is created with same configuration
7. **Validate** — Health checks verify the new container is running correctly
8. **Finalise/Rollback** — If validation passes, maintenance label is removed; if it fails, snapshot is restored

## Policy Recommendations

- **Auto**: Use for stable, well-tested images with reliable release processes (e.g., Nginx, Redis)
- **Manual**: Use for business-critical services where downtime requires approval
- **Pinned**: Use for containers with known version dependencies or when updates are managed externally
