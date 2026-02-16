# Dashboard

The Docker-Sentinel dashboard provides a real-time overview of all your Docker containers and their update status.

![Docker-Sentinel Dashboard](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/dashboard.png)

## Stat Cards

Four clickable stat cards at the top of the dashboard provide at-a-glance status. Clicking a card filters the container list to show only the relevant containers.

| Card | Shows | Click Action |
|------|-------|--------------|
| **Total** | Total number of containers | Show all containers (clear filters) |
| **Running** | Currently running containers | Filter to running only |
| **Updates Pending** | Containers with available updates | Filter to updatable containers |
| **Rate Limits** | Docker Hub pull quota remaining | Navigate to registry settings |

## Container Table

Containers are displayed in a table with expandable rows. Each row shows the container name, image tag, status indicator, registry source badge, and update availability.

### Stack Grouping

Containers sharing a Docker Compose project (via the `com.docker.compose.project` label) are automatically grouped into collapsible stacks. Standalone containers appear outside any stack group.

- **Stack header** -- shows the stack name and container count
- **Expand/collapse** -- click the stack header to show or hide its containers
- **Drag-and-drop reordering** -- click and hold a stack header, drag to the desired position, and release. The custom order is saved and persists across page reloads

### Status Indicators

| Indicator | Meaning |
|-----------|---------|
| Green dot | Container is running |
| Grey dot | Container is stopped |
| Amber badge | Update available |

### Registry Source Badges

Each container displays a colour-coded badge indicating where its image comes from:

| Badge | Registry |
|-------|----------|
| Blue | Docker Hub |
| Green | GitHub Container Registry (GHCR) |
| Orange | LinuxServer Container Registry (LSCR) |
| Purple | Gitea Container Registry |
| Grey | Custom or unknown registry |

## Filter Pills

Filter pills below the stat cards let you quickly narrow down the container list:

| Filter | Shows |
|--------|-------|
| **Running** | Only running containers |
| **Stopped** | Only stopped containers |
| **Updatable** | Containers with pending updates |
| **A-Z** | Alphabetical sort by container name |
| **Status** | Sort by status (running first, then stopped) |

Active filters are highlighted. Click a filter again to toggle it off. Filters combine with stat card clicks -- clicking "Running" on the stat card is equivalent to activating the Running filter pill.

## Bulk Actions

Select multiple containers using the checkboxes next to each container name, then use the bulk actions menu:

1. Check the boxes for the target containers
2. Click the **Bulk Actions** button in the header
3. Choose an operation:
   - **Set Policy** -- change the [update policy](Update-Policies) for all selected containers
   - **Approve Updates** -- approve pending updates for selected manual-policy containers
   - **Start All** -- start all selected stopped containers
   - **Stop All** -- stop all selected running containers

## Live Updates

The dashboard uses Server-Sent Events (SSE) for real-time updates without full page reloads:

- **Container state changes** appear immediately (started, stopped, restarted)
- **Scan progress** updates inline as Sentinel checks registries
- **Scan timer** -- a ticking countdown in the header shows the time remaining until the next scan
- **Policy changes** made by other users reflect instantly

## Scan Controls

- **Scan Now** button in the header triggers an immediate full scan
- **Pause/Resume** toggle pauses the automatic scan scheduler
- The scan timer resets after each scan completes

## Accordion State

The expanded/collapsed state of container rows and stack groups is saved to your browser's local storage:

- State persists across page reloads
- Each container's state is tracked independently
- Clear browser data to reset all accordion states

## Swarm Services

When Sentinel is running on a Docker Swarm manager node, a dedicated **Swarm Services** section appears below the standalone containers. Swarm mode is detected automatically -- no configuration is needed.

### Service Rows

Each service is displayed as a row with the following columns:

| Column | Description |
|--------|-------------|
| **Name** | Service name (clickable, links to the [service detail page](Swarm-Mode#service-detail-page)) |
| **Image** | Image reference with tag |
| **Registry** | Colour-coded source badge (same badges as standalone containers) |
| **Policy** | Update policy dropdown (auto, manual, pinned) |
| **Replicas** | Running/desired count (e.g. `3/3`) |
| **Actions** | Update, rollback, and scale buttons |

Services with available updates show a version arrow indicating the current and available versions.

### Expandable Task Details

Clicking a service row expands it to show the individual tasks running across the Swarm. Each task displays the node it is assigned to, its current state, and the image version it is running. This is useful for verifying that a rolling update has propagated to all replicas.

### Service Actions

From the dashboard, you can:

- **Update** -- trigger a rolling update to the latest available image
- **Rollback** -- revert to the previous service spec using Docker's native rollback
- **Scale** -- adjust the replica count, including scaling to zero

For full details on Swarm features, see [Swarm Mode](Swarm-Mode).

## Navigation

The dashboard header provides links to other pages:

| Page | Description |
|------|-------------|
| **Queue** | [Pending updates](Pending-Updates) awaiting approval |
| **History** | [Update history](History-and-Logs) with timestamps and outcomes |
| **Logs** | [Activity log](History-and-Logs) of all dashboard actions |
| **Settings** | [Configuration](Configuration), [notifications](Notifications), [authentication](Authentication) |

## See Also

- [Container Detail](Container-Detail) -- detailed view of a single container
- [Update Policies](Update-Policies) -- how auto, manual, and pinned policies work
- [Pending Updates](Pending-Updates) -- managing the update queue
