# Web Dashboard

Docker-Sentinel includes a comprehensive web dashboard for monitoring and managing container updates.

## Dashboard Overview

The main dashboard provides at-a-glance status of your Docker infrastructure.

### Stat Cards

Four clickable stat cards at the top of the dashboard:

| Card | Shows | Click Action |
|------|-------|--------------|
| **Total** | Total number of containers | Shows all containers |
| **Running** | Currently running containers | Filters to running only |
| **Updates Pending** | Containers with available updates | Filters to updatable containers |
| **Rate Limits** | Docker Hub pull quota remaining | Shows registry settings |

### Real-Time Updates

The dashboard uses Server-Sent Events (SSE) for live updates:
- Container state changes appear immediately
- Scan progress updates without page refresh
- Ticking countdown timer shows time until next scan

## Stack Grouping

Containers sharing a Docker network are automatically grouped into collapsible stacks.

### Stack Display

- **Stack header** — Shows stack name (network name) and container count
- **Expand/collapse** — Click the stack header to show or hide containers
- **Visual hierarchy** — Indented containers with connection indicator

### Drag-and-Drop Reordering

Customise the order of stacks on the dashboard:

1. Click and hold a stack header
2. Drag to the desired position
3. Release to drop
4. Order is saved to localStorage and persists across page reloads

## Filter Pills

Quickly filter containers using the filter pills below the stat cards:

| Filter | Shows |
|--------|-------|
| **Running** | Only running containers |
| **Stopped** | Only stopped containers |
| **Updatable** | Containers with pending updates |
| **A-Z** | Alphabetical sort by container name |
| **Status** | Sort by status (running first, then stopped) |

Active filters are highlighted. Click again to toggle off.

## Container Accordion Panels

Each container is displayed as an expandable accordion panel.

### Collapsed View

Shows:
- Container name
- Current image tag
- Status indicator (running/stopped)
- Registry source badge
- Update available indicator

### Expanded View

Reveals detailed information and controls:

#### Version Information
- **Current tag** — Image tag as specified in container config
- **Resolved version** — Actual version number behind the tag
- **Digest** — Immutable SHA256 reference
- **Available version** — New version if update is pending

#### Registry Source Badge

Colour-coded badge indicating image source:
- **Docker Hub** — Blue badge
- **GHCR** — Green badge
- **LSCR** — Orange badge
- **Gitea** — Purple badge
- **Custom** — Grey badge

#### Policy Controls

- **Update Policy** dropdown — Change between auto/manual/pinned
- **Notification Mode** dropdown — Override global notification behaviour
- Bulk action checkbox — Select for batch operations

#### Snapshot and Rollback

- **Snapshot list** — View all saved configuration snapshots with timestamp
- **Rollback button** — Restore container to previous snapshot
- **Rollback confirmation** — Requires approval before executing

#### Update History

Chronological list of updates for this container:
- Timestamp
- Old version → new version
- Status (succeeded/failed/rolled back)
- Duration

## Container Controls

### Individual Controls

Available from the expanded accordion panel:

- **Start** — Start a stopped container
- **Stop** — Gracefully stop a running container (30s timeout)
- **Restart** — Stop and start the container
- **Rollback** — Restore to previous snapshot (requires confirmation)

### Bulk Actions

Select multiple containers using checkboxes and perform batch operations:

1. Check the boxes for target containers
2. Click **Bulk Actions** in the header
3. Choose operation:
   - **Set Policy** — Change update policy for all selected
   - **Approve Updates** — Approve pending updates for selected manual-policy containers
   - **Start All** — Start all selected stopped containers
   - **Stop All** — Stop all selected running containers

## Update Queue Page

Navigate via the **Queue** link in the header.

### Queue Display

Table view of pending updates:

| Column | Information |
|--------|-------------|
| Container | Name and current image |
| Current Version | Resolved version and digest |
| Available Version | New version and digest |
| Policy | Current policy (should be manual) |
| Actions | Approve / Reject / Ignore buttons |

### Queue Actions

- **Approve** — Allow the update to proceed (queues immediately)
- **Reject** — Dismiss this update (will reappear if version changes)
- **Ignore** — Permanently ignore this update (persists until container is manually updated)

### Bulk Queue Actions

- Select multiple pending updates using checkboxes
- **Approve All** — Batch approve selected updates
- **Reject All** — Batch reject selected updates

## History Page

Navigate via the **History** link in the header.

### History Display

Chronological list of all update activity (newest first):

- **Timestamp** — When the update occurred
- **Container** — Name of updated container
- **Type** — Update succeeded / Update failed / Rollback succeeded / Rollback failed
- **Version change** — Old version → new version
- **Duration** — How long the update took
- **Details** — Expandable panel with error logs (for failures)

### History Filtering

- **Date range** — Filter by time period
- **Container** — Show history for specific container
- **Type** — Filter by event type (success/failure/rollback)

## Logs Page

Navigate via the **Logs** link in the header.

### Log Display

Real-time activity log with:
- **Timestamp** — When the event occurred
- **Level** — INFO / WARN / ERROR
- **Component** — Which Sentinel component logged the event
- **Message** — Log message

### Log Controls

- **Search** — Filter logs by keyword
- **Level filter** — Show only selected log levels
- **Auto-scroll** — Toggle automatic scroll to newest entries
- **Clear** — Clear current log view (does not delete persisted logs)

## Settings Page

Navigate via the **Settings** link in the header.

### Settings Tabs

| Tab | Configuration |
|-----|---------------|
| **Scanning** | Scan interval, ignored containers, default policy |
| **Notifications** | Channels, event types, notification modes |
| **Registries** | Credentials, rate limits, GHCR alternatives |
| **Appearance** | Theme, dark mode, dashboard layout |
| **General** | API token, web port, database path |
| **About** | Version info, uptime, runtime stats, integration status |
| **Security** | Authentication, session management, API access |

### Scanning Tab

- **Scan interval** — How often to check for updates (default: 6 hours)
- **Ignored containers** — Exclude containers by name pattern
- **Default policy** — Policy for unlabelled containers (default: manual)

### Registries Tab

- **Add registry** — Configure Docker Hub, GHCR, or custom registry
- **Test credentials** — Verify authentication before saving
- **Rate limit status** — Current Docker Hub quota

### Appearance Tab

- **Theme** — Light / Dark / Auto (follows system preference)
- **Dashboard layout** — Compact / Comfortable / Spacious
- **Stack grouping** — Enable/disable automatic stack grouping

### About Tab

Displays:
- Sentinel version number
- Go version
- Uptime since last restart
- Runtime stats (memory usage, goroutines)
- Integration status (Docker API, BoltDB, notification providers)
- Links to GitHub repository, documentation, issues

### Security Tab

- **API authentication** — Enable/disable token-based API auth
- **Generate token** — Create new API access token
- **Session timeout** — Automatic logout after inactivity (default: 24 hours)

## Dashboard Footer

Persistent footer at the bottom of all pages:
- **Version number** — Current Sentinel version (e.g., `v1.0.0`)
- **Beta notice** — Indicates pre-release status if applicable
- **Links** — GitHub repository, documentation, support

## Accordion State Persistence

The expanded/collapsed state of container accordion panels is saved to localStorage:
- State persists across page reloads
- State is per-container (expanding one container does not affect others)
- Clear browser data to reset accordion state

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `/` | Focus search/filter input |
| `Esc` | Clear search/filter |
| `r` | Refresh dashboard (re-fetch data) |
| `?` | Show keyboard shortcuts help |

## Mobile Responsiveness

The dashboard is fully responsive:
- **Desktop** — Full multi-column layout with all controls visible
- **Tablet** — Stacked layout with collapsible sidebar
- **Mobile** — Single-column layout with hamburger menu for navigation

Drag-and-drop reordering is disabled on mobile (tap to expand/collapse only).
