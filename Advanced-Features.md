# Advanced Features

This page covers Docker-Sentinel's advanced capabilities: image cleanup, cron scheduling, dependency-aware updates, lifecycle hooks, Prometheus metrics, Docker-Guardian integration, and self-update.

## Image Cleanup

After a successful update, the old image is no longer needed. When image cleanup is enabled (the default), Sentinel automatically removes the old image to free disk space.

**Configuration:**

| Method | Setting |
|--------|---------|
| Environment variable | `SENTINEL_IMAGE_CLEANUP=true` (default) |
| Web UI | **Settings > Scanning > Image Cleanup** toggle |
| API | `POST /api/settings` |

Sentinel only removes images that are no longer referenced by any container. If another container is using the same image, it is not removed.

The Prometheus metric `sentinel_image_cleanups_total` tracks the number of images cleaned up.

## Cron Scheduling

In addition to the regular poll interval (`SENTINEL_POLL_INTERVAL`), you can set a cron expression for precise scan timing.

**Configuration:**

```bash
-e SENTINEL_SCHEDULE="0 2 * * *"    # Every day at 2:00 AM
```

Or from the web UI: **Settings > Scanning > Cron Schedule**.

### Cron Expression Syntax

```
┌───────── minute (0-59)
│ ┌───────── hour (0-23)
│ │ ┌───────── day of month (1-31)
│ │ │ ┌───────── month (1-12)
│ │ │ │ ┌───────── day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * *
```

### Examples

| Expression | Schedule |
|------------|----------|
| `0 2 * * *` | Every day at 2:00 AM |
| `0 */6 * * *` | Every 6 hours on the hour |
| `30 3 * * 1` | Every Monday at 3:30 AM |
| `0 4 1 * *` | First day of each month at 4:00 AM |
| `0 2 * * 1-5` | Weekdays at 2:00 AM |

### How Cron and Poll Interval Interact

When both are set, scans trigger on **either** condition:

- The cron expression fires at the scheduled time
- The poll interval timer elapses

For example, with `SENTINEL_POLL_INTERVAL=12h` and `SENTINEL_SCHEDULE="0 2 * * *"`, scans will run at 2:00 AM daily **and** every 12 hours from the last scan.

To use cron-only scheduling, set a very long poll interval (e.g. `SENTINEL_POLL_INTERVAL=8760h`).

## Dependency-Aware Updates

When enabled (the default), Sentinel uses topological sorting to ensure containers are updated in the correct order based on their dependencies.

**Configuration:**

```bash
-e SENTINEL_DEPS=true    # Default
```

Or from the web UI: **Settings > Scanning > Dependency-Aware Updates**.

### How It Works

1. Sentinel reads `sentinel.depends-on` labels and `com.docker.compose.depends_on` labels from all containers
2. A dependency graph is built
3. When multiple containers have updates available, Sentinel sorts them topologically -- dependencies are updated first, dependents are updated after
4. If a dependency's update fails, its dependents are skipped to avoid cascading failures

### Setting Dependencies

Use the `sentinel.depends-on` label with a comma-separated list of container names:

```bash
# App depends on database
docker run -d \
  --label sentinel.depends-on=postgres \
  --name myapp \
  myapp:latest

# Proxy depends on app
docker run -d \
  --label sentinel.depends-on=myapp \
  --name proxy \
  nginx:latest
```

This creates the chain: `postgres` -> `myapp` -> `proxy`. Updates proceed in this order.

### Network Mode Dependencies

Containers using `--network=container:other` are automatically treated as depending on the network source container. No label is needed for this case.

### Cycle Detection

If the dependency graph contains a cycle (e.g. A depends on B, B depends on C, C depends on A), Sentinel logs a warning and updates those containers without ordering guarantees.

### Unknown Dependencies

References to containers that don't exist are silently ignored. This allows you to define dependencies on external containers that Sentinel doesn't manage.

## Lifecycle Hooks

Lifecycle hooks let you execute custom commands inside containers before or after updates. Common use cases include database backups, cache warming, and conditional update skipping.

**Configuration:**

```bash
-e SENTINEL_HOOKS=true          # Enable hooks (default: false)
-e SENTINEL_HOOKS_WRITE_LABELS=false  # Persist hooks as labels (default: false)
```

Or from the web UI: **Settings > Advanced > Lifecycle Hooks**.

### Hook Types

| Hook | When It Runs | Use Case |
|------|-------------|----------|
| **Pre-update** | Before the container is stopped for update | Database dumps, graceful shutdown, backup |
| **Post-update** | After the new container starts and passes health check | Cache warming, migration scripts, smoke tests |

### Creating Hooks

From the web UI:

1. Navigate to **Settings > Hooks** (or the container detail page)
2. Click **Add Hook**
3. Select the container, hook type (pre-update or post-update), and enter the command
4. Click **Save**

### Exit Code 75 (Skip)

If a pre-update hook returns exit code **75**, the update is aborted without error. This allows conditional updates:

```bash
# Only update if not in a maintenance window
#!/bin/sh
HOUR=$(date +%H)
if [ "$HOUR" -ge 9 ] && [ "$HOUR" -le 17 ]; then
  echo "Business hours - skipping update"
  exit 75
fi
```

Any other non-zero exit code is treated as a hook failure, and the update is aborted with an error notification.

### Label Persistence

When `SENTINEL_HOOKS_WRITE_LABELS=true`, hook configuration is written as Docker labels on the container. This makes hooks portable -- they survive container recreation by external tools (Docker Compose, Portainer, etc.).

## Prometheus Metrics

Sentinel exposes 10 Prometheus metrics at the `/metrics` endpoint.

**Configuration:**

```bash
-e SENTINEL_METRICS=true    # Default: false
```

Or from the web UI: **Settings > Advanced > Metrics**.

### Available Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `sentinel_containers_total` | Gauge | Total number of containers on the host |
| `sentinel_containers_monitored` | Gauge | Number of containers being monitored for updates |
| `sentinel_updates_total` | Counter (by status) | Total container updates by outcome (success/failure) |
| `sentinel_update_duration_seconds` | Histogram | Duration of container update operations |
| `sentinel_scan_duration_seconds` | Histogram | Duration of update scan operations |
| `sentinel_scans_total` | Counter | Total number of update scans performed |
| `sentinel_pending_updates` | Gauge | Number of containers with available updates |
| `sentinel_queued_updates` | Gauge | Number of updates waiting in the approval queue |
| `sentinel_image_cleanups_total` | Counter | Total old images cleaned up after updates |
| `sentinel_registry_errors_total` | Counter (by registry) | Registry check errors by registry hostname |

### Scrape Configuration

Add Sentinel to your Prometheus configuration:

```yaml
scrape_configs:
  - job_name: 'docker-sentinel'
    scrape_interval: 30s
    static_configs:
      - targets: ['sentinel-host:8080']
```

If [authentication](Authentication) is enabled, configure a bearer token:

```yaml
scrape_configs:
  - job_name: 'docker-sentinel'
    scrape_interval: 30s
    bearer_token: 'your-api-token'
    static_configs:
      - targets: ['sentinel-host:8080']
```

### Grafana Dashboard Tips

- Use `sentinel_containers_total` and `sentinel_containers_monitored` for a container overview panel
- Track update velocity with `rate(sentinel_updates_total[24h])`
- Alert on `sentinel_registry_errors_total` increasing to catch registry authentication failures
- Monitor `sentinel_queued_updates` to alert when manual approvals are piling up
- Use `sentinel_scan_duration_seconds` to detect performance degradation

![Settings - General](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/settings-general.png)

## Docker-Guardian Integration

[Docker-Guardian](https://github.com/Will-Luck/Docker-Guardian) is a companion tool that automatically restarts unhealthy containers. Sentinel integrates with it via the `sentinel.maintenance` label.

### How It Works

1. Before updating a container, Sentinel sets `sentinel.maintenance=true` as a Docker label
2. Docker-Guardian checks for this label before restarting containers -- if present, it skips the restart
3. After the update completes (or after a rollback), Sentinel removes the maintenance label
4. Docker-Guardian resumes normal monitoring

This prevents Docker-Guardian from interfering with Sentinel's update process by restarting a container that was intentionally stopped for an update.

### No Configuration Needed

The integration is automatic. If Docker-Guardian is running, it respects the maintenance label. If Docker-Guardian is not running, the label is harmless.

## Self-Update

Docker-Sentinel can detect and update its own container image. By default, Sentinel treats itself like any other container and applies the assigned update policy.

### Preventing Self-Update

Add the `sentinel.self=true` label to prevent Sentinel from updating itself:

```bash
docker run -d \
  --label sentinel.self=true \
  --name docker-sentinel \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

### Manual Self-Update via API

Trigger a self-update from the API:

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/self-update
```

Sentinel uses an ephemeral helper container to pull the new image and recreate itself. The dashboard connection will drop during the update -- reconnect after 10-30 seconds.

### Self-Update Behaviour

- Sentinel takes a snapshot of its own configuration before updating
- The `sentinel-data` volume preserves all database state across the update
- If the new version fails to start, Docker's `--restart unless-stopped` policy will restart it with the same image

## See Also

- [Configuration](Configuration) -- environment variables for all advanced features
- [Container Labels](Container-Labels) -- `sentinel.depends-on`, `sentinel.self`, `sentinel.maintenance`
- [REST API](REST-API) -- endpoints for hooks, metrics, and self-update
- [Troubleshooting](Troubleshooting) -- debugging advanced features
