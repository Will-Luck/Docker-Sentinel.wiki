# Container Detail

The container detail page provides a comprehensive view of a single container, including its image information, update history, snapshots, and management controls.

![Container Detail](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/container-detail.png)

## Overview Section

The top of the detail page shows:

| Field | Description |
|-------|-------------|
| **Container Name** | The Docker container name |
| **Image** | Full image reference (e.g. `nginx:1.25.4`) |
| **Status** | Running (green) or Stopped (grey) indicator |
| **Container ID** | Truncated Docker container ID with a **copy** button for the full ID |
| **Registry** | Source badge (Docker Hub, GHCR, LSCR, Gitea, or custom) |
| **Created** | When the container was created |

## Collapsible Sections

The detail page is organised into collapsible accordion sections. Each section's open/close state is remembered across page reloads.

### Update Policy

Displays the current update policy and allows changing it. Uses radio cards with descriptions explaining each option:

- **Auto** -- updates applied automatically when a new image is detected
- **Manual** -- updates queued for approval in the dashboard
- **Pinned** -- container is never checked or updated

Changes take effect immediately. See [Update Policies](Update-Policies) for full details.

### Notification Preferences

Override the global [notification mode](Notifications#notification-modes) for this specific container:

| Mode | Behaviour |
|------|-----------|
| **Default** | Use the global notification setting |
| **Immediate + summary** | Alert immediately on detection, plus daily digest |
| **Every scan** | Alert on every scan cycle that finds this update |
| **Summary only** | Include in daily digest only, no immediate alerts |
| **Silent** | No notifications for this container |

### Available Versions

When Sentinel has checked the registry, this section shows:

- **Current version** -- the resolved version behind the running tag
- **Current digest** -- the SHA256 digest of the running image
- **Latest version** -- the newest available version (if different from current)
- **Available tags** -- other semver tags discovered in the registry
- **GHCR alternative** -- if the image is from Docker Hub and a GHCR mirror exists, a "Switch to GHCR" button is shown

### Update History

A chronological list of all updates for this container:

- Timestamp
- Old version to new version
- Outcome (succeeded, failed, rolled back)
- Duration

This is a filtered view of the same data shown on the [History](History-and-Logs) page.

### Snapshots

All saved configuration snapshots for this container. Snapshots are taken before every update and stored in BoltDB.

Each snapshot shows:
- **Timestamp** -- when the snapshot was taken
- **Image** -- the image at the time of the snapshot
- **Rollback** button -- restore the container to this snapshot's configuration

## Actions

The detail page provides several action buttons:

| Action | Description |
|--------|-------------|
| **Check for Updates** | Trigger a registry check for this container only |
| **Update Now** | Immediately update to the latest available version (bypasses the queue) |
| **Start** | Start a stopped container |
| **Stop** | Gracefully stop a running container |
| **Restart** | Stop and start the container |
| **Rollback** | Restore the container to its most recent snapshot |

Actions that modify the container (Update, Stop, Restart, Rollback) require confirmation before executing. When [authentication](Authentication) is enabled, the action and the user who performed it are recorded in the [activity log](History-and-Logs).

## GHCR Alternative

If the container uses a Docker Hub image and Sentinel has detected a GHCR (GitHub Container Registry) mirror:

1. An indicator shows "GHCR Available" with the alternative image path
2. Clicking **Switch to GHCR** will:
   - Pull the GHCR image
   - Recreate the container with the new image path
   - Preserve all volumes, networks, environment variables, and labels

This is useful for avoiding Docker Hub rate limits. The switch follows the container's update policy -- `auto` containers switch immediately, `manual` containers queue the switch for approval.

## Accessing the Detail Page

Navigate to a container's detail page by:

- Clicking the container name on the [dashboard](Dashboard)
- Clicking a container name in the [queue](Pending-Updates) or [history](History-and-Logs)
- Navigating directly to `/containers/{name}` in your browser

## See Also

- [Dashboard](Dashboard) -- overview of all containers
- [Update Policies](Update-Policies) -- how policies work
- [Notifications](Notifications) -- per-container notification overrides
- [REST API](REST-API) -- `GET /api/containers/{name}` for programmatic access
