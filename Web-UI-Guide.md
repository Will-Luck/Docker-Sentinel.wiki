# Web UI Guide

Walkthrough of every page in the Docker-Sentinel web interface.

---

## Login

![Login](images/login.png)

Supports password and passkey (WebAuthn) authentication.

| Detail | Value |
| --- | --- |
| Rate limit | 5 attempts per IP per 5 minutes |
| Account lockout | 10 failures locks the account for 30 minutes |
| Passkey button | Appears when at least one passkey is registered for the account |

---

## Dashboard

![Dashboard](images/dashboard.png)

The main view. Container state updates in real time via Server-Sent Events (SSE). A live scan countdown timer shows time until the next scheduled scan. Stopped containers are shown by default; this can be toggled in **Settings > Appearance**.

### Stat Cards

Four clickable cards at the top; clicking a card applies the corresponding filter to the list.

| Card | Filters to |
| --- | --- |
| Total | All containers |
| Running | Running containers only |
| Updates Pending | Containers with an available update |
| Rate Limits | Containers affected by Docker Hub rate limits |

### Filter Pills and Sorting

Pills filter by state (Running, Stopped, Updatable). Multiple pills combine. Sort options: alphabetical or by status.

### Stack Grouping

Containers are grouped by Docker Compose project (from the `com.docker.compose.project` label). Stack order is configurable via drag-and-drop; ungrouped containers appear at the bottom.

### Container Row

| Column | Description |
| --- | --- |
| Name | Container name; click to open Container Detail |
| Image | Current image and tag |
| Policy | Active update policy (dropdown to change) |
| Status | Running / Exited / Updating; clickable badges for update and start/stop actions |
| Ports | Published port mappings with clickable links |

Status badges are interactive: hovering a running container shows a Stop badge, hovering a stopped container shows a Start badge. When an update is available, the badge becomes a clickable Update trigger.

### Ports Column

Port mappings are shown as clickable chips. When Nginx Proxy Manager is configured in Connectors, port chips link to the proxy domain instead of the raw host:port. Containers with many ports show the first two with a "+N more" expander.

![Dashboard Ports](images/dashboard-ports.png)

### Bulk Actions (Manage Mode)

![Dashboard Manage Mode](images/dashboard-manage.png)

Click **Manage** to enter manage mode. Select multiple containers using the row checkboxes, then use the bulk action bar to change policy across all selected containers in one operation.

All pages support Light, Dark, and Auto (follows system preference) themes.

---

## Update Queue

![Queue](images/queue.png)

Lists pending updates for containers with `manual` policy. Shows current and available versions for each entry.

| Action | Effect |
| --- | --- |
| Approve | Pulls new image and recreates the container immediately |
| Reject | Dismisses this pending update |
| Ignore | Suppresses alerts for this specific version permanently |

---

## Container Detail

![Container Detail](images/container-detail.png)

Reached by clicking a container name on the Dashboard.

| Section | Content |
| --- | --- |
| Image Info | Current image, tag, digest, registry source badge |
| Available Versions | Version list from the registry |
| GHCR Alternative | One-click migration when a GHCR mirror is detected |
| Snapshots | Pre-update snapshots available for rollback |
| Policy Override | Per-container policy distinct from the global default |
| Notification Mode | Override notification behaviour for this container only |
| Version History | Timestamped log of every update applied to this container |

---

## Update History

![History](images/history.png)

Chronological log of every update Sentinel has applied. Each entry shows container name, old version, new version, timestamp, and outcome (success / failure). Filterable and searchable.

---

## Activity Logs

![Logs](images/logs.png)

All system and user actions with timestamps. When authentication is enabled, records which user triggered each action. Searchable by container name, action type, or username.

---

## Images

![Images](images/images.png)

Lists all Docker images on the host (or across all cluster hosts). Manage mode lets you select and remove unused images in bulk. Automatically filters to unused images when entering manage mode.

---

## Settings

![Settings](images/settings-general.png)

Divided into tabs:

### General / Scanning

![Scanning](images/settings-scanning.png)

| Setting | Description |
| --- | --- |
| Poll interval | How often Sentinel checks registries for new images |
| Grace period | Delay between detecting an update and acting on it |
| Default policy | Fallback for containers without a label override |
| Container filters | Include/exclude containers by name pattern |
| Cron schedule | Alternative to poll interval; accepts a cron expression |
| `:latest` auto-update | Whether digest changes on `:latest` tags trigger updates |
| Image cleanup | Remove old images after a successful update |
| Dependency-aware ordering | Topologically sort updates by `sentinel.depends-on` declarations |

On every Settings page, each setting shows the value in effect and whether it is saved or comes from the environment. Apply and Save buttons send nothing while they show what was loaded, so an untouched save cannot turn an environment value into a saved override. Toggles that the environment can also set say when they now override it. A History scan summary counts every container and service a scan looks at in exactly one figure, with "check failed" as its own.

### Notification Channels

![Notifications](images/settings-notifications.png)

Add, edit, test, and delete notification providers. Supported: Gotify, Slack, Discord, Ntfy, Telegram, Pushover, Email, MQTT, Apprise, Webhook. Each channel has per-event filtering. See [[Notifications]].

### Registries

![Registries](images/settings-registries.png)

Credential management for private registries. Docker Hub rate limit status is displayed here. Credentials are applied automatically when pulling image metadata, and Sentinel sends the stored logins to Docker for every pull and digest lookup (including Swarm service updates and remote hosts), so a private registry needs no `docker login` on the host. Registries that answer with a Bearer challenge (such as lscr.io and GitLab) work too. A registry whose stored login was rejected (401 or 403) is marked here.

A **cloud registry logins** form covers AWS ECR (region, access key, secret key), Azure ACR (tenant ID, client ID, client secret, login server) and Google GCR / Artifact Registry (service account JSON). They are used for tag listing, digest lookups and pulls for a matching host when no login is stored for that host. Secrets are never shown again once saved; leave a secret blank to keep it. A restart applies a change.

### Lifecycle Hooks

On the Scanning tab, shown after **Show Advanced**. Two toggles: **Lifecycle hooks** (`SENTINEL_HOOKS`) turns hook execution on, and **Write hook labels** (`SENTINEL_HOOKS_WRITE_LABELS`) writes hooks saved through the REST API onto recreated containers as labels. A value saved here overrides the environment variable. There is no hook editor in the web UI: hooks come from `sentinel.hook.*` labels or the REST API. See [Lifecycle Hooks](Lifecycle-Hooks).

### Security

![Security](images/settings-security.png)

TLS configuration and session settings.

**Signature Verification** sets the mode (disabled, warn, enforce), the cosign path and the keyless fields: **Signer identity**, **Identity is a pattern** and **OIDC issuer**. Keyless verification refuses unless the expected signer is set. See [Configuration Reference](Configuration-Reference#signature-verification). Settings also shows whether Trivy is available.

**System Settings** has a **History retention** field: days of update history and activity log to keep (0 keeps everything). A value saved there overrides `SENTINEL_HISTORY_RETENTION_DAYS`, and the page says which one is in effect.

On the user list, administrators can use **Allow SSO link** and remove a user's SSO link. Signed-in users link their SSO identity from the **Account** page.

### Appearance

![Appearance](images/settings-appearance.png)

Theme selector (Light, Dark, Auto), default group collapse behaviour, and dashboard column visibility toggles. Stored per-browser.

### About

Running version, build date, uptime, Go runtime version, and memory statistics. Self-update trigger.

Self-update works when Sentinel publishes a host port. Sentinel sets the replacement up and starts a short-lived helper container from the image the running instance uses (the Docker socket must be mounted in the Sentinel container). The helper stops the old container, starts the new one, waits for it to stay up (and healthy, if it has a health check) and puts the old one back if it does not. The outcome is left in the data directory and logged by the new instance on startup. If the socket is not mounted (a TCP Docker host), the in-process swap is used instead, which needs no published ports. In enforce mode the new image goes through the signature gate first.

---

## Cluster Management

![Cluster](images/cluster.png)

Only visible when `SENTINEL_CLUSTER=true`. Manages enrolled Agent hosts.

| Column | Description |
| --- | --- |
| Host | Hostname registered at enrolment |
| Status | Online / Offline / Paused |
| Last Seen | Timestamp of last Agent heartbeat |
| Actions | Pause / Resume, Revoke, Remove |

- **Pause**: no new updates for the host from any path (a rollback still goes through) while keeping it enrolled; **Resume** ends the pause
- **Revoke**: invalidates the host certificate; Agent must re-enrol
- **Remove**: deletes the host record entirely

Click **Generate Token** to produce a one-time enrolment token for a new Agent.

![Cluster Enrol](images/cluster-enroll.png)

### Connectors

![Connectors NPM](images/connectors.png)

Nginx Proxy Manager integration. Configure the URL and credentials to enable port-to-URL mapping and proxy host management from within Sentinel.

### Swarm Services

![Service Detail](images/service-detail.png)

When Docker Swarm is active, Swarm services appear in a separate section on the dashboard with replica counts and published ports. Click a service name to view its detail page showing task distribution across nodes.

---

## Recent UI Changes (v2.12.x)

- **Stopped containers visible by default.** The dashboard now shows stopped containers alongside running ones. Toggle this in **Settings > Appearance** or via the `SENTINEL_SHOW_STOPPED` environment variable.
- **Dashboard no longer gets stuck on "Updating".** After approving an update from the queue, the dashboard previously could show a permanent "Updating" badge if the SSE event was missed between page render and connection. The SSE reconnect handler now catches up by refreshing any rows still showing the updating state.
- **Swarm task row alignment.** Swarm service task rows now use correct `colspan` values, keeping columns aligned with the service header row.
- **Images page column alignment.** The Images table columns are correctly aligned in both normal and manage mode, with the `colspan` adjusting for the checkbox column.
