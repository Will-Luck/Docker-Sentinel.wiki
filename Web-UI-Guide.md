# Web UI Guide

Walkthrough of every page in the Docker-Sentinel web interface.

---

## Login

![Login](images/01-login.png)

Supports password and passkey (WebAuthn) authentication.

| Detail | Value |
| --- | --- |
| Rate limit | 5 attempts per IP per 5 minutes |
| Account lockout | 10 failures locks the account for 30 minutes |
| Passkey button | Appears when at least one passkey is registered for the account |

---

## Dashboard

![Dashboard](images/02-dashboard.png)

The main view. Container state updates in real time via Server-Sent Events (SSE) — no polling or page reload required. A live scan countdown timer shows time until the next scheduled scan.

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
| Name | Container name; links to Container Detail |
| Image | Current image and tag |
| Policy | Active update policy |
| Status | Running / Exited / Updating |
| Registry | Source registry badge (Docker Hub, GHCR, private) |
| Update | Available version when a newer image is found |
| Actions | Start, Stop, Restart, Rollback controls |

### Bulk Actions

Select multiple containers using the row checkboxes, then use the bulk action bar to change policy across all selected containers in one operation.

![Dashboard Light](images/02-dashboard-light.png)

All pages support Light, Dark, and Auto (follows system preference) themes.

---

## Update Queue

![Queue](images/03-queue.png)

Lists pending updates for containers with `manual` policy. Shows current and available versions for each entry.

| Action | Effect |
| --- | --- |
| Approve | Pulls new image and recreates the container immediately |
| Reject | Dismisses this pending update |
| Ignore | Suppresses alerts for this specific version permanently |

---

## Container Detail

![Container Detail](images/04-container-detail.png)

Reached by clicking a container name on the Dashboard.

| Section | Content |
| --- | --- |
| Image Info | Current image, tag, digest, registry source badge |
| Available Versions | Version list from the registry |
| GHCR Alternative | One-click migration when a GHCR mirror is detected |
| Snapshots | Pre-update snapshots available for rollback |
| Policy Override | Per-container policy distinct from the global default |
| Notification Mode | Override notification behaviour for this container only |
| Lifecycle Hooks | View and manage pre/post update hook commands |
| Container Logs | Quick tail of container logs with line count selector (50/100/200/500) |
| Version History | Timestamped log of every update applied to this container |

---

## Update History

![History](images/05-history.png)

Full chronological log of every update Sentinel has applied. Each entry shows container name, old version, new version, timestamp, and outcome (success / failure / rollback). Filterable and searchable. Export to CSV or JSON for audit trails.

---

## Activity Logs

![Logs](images/06-logs.png)

All system and user actions with timestamps. When authentication is enabled, records which user triggered each action. Searchable by container name, action type, or username.

---

## Images

![Images](images/07-images.png)

Dedicated image management page listing all Docker images on the host.

| Column | Description |
| --- | --- |
| Repository Tags | Image name and tag (multiple tags shown on separate lines) |
| Image ID | Short 12-character SHA256 digest |
| Size | Image size on disk |
| Created | Relative creation time |
| Status | In Use / Unused badge |
| Actions | Remove button (disabled for in-use images) |

### Filtering and Sorting

- **All / In Use / Unused** filter pills
- **Status / A-Z** sort pills

### Manage Mode

Click **Manage** to enter multi-select mode. The view auto-switches to Unused images (only unused images can be selected). Select images individually or use the header checkbox to select all. The bulk action bar allows removing all selected images at once.

### Prune Dangling

Click **Prune Dangling** to remove all untagged, unused images in one operation. Shows the number of images removed and space reclaimed.

---

## Settings

![Settings](images/07-settings.png)

Divided into tabs:

### Scanning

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

### Notification Channels

Add, edit, test, and delete notification providers. Supported: Gotify, Slack, Discord, Ntfy, Telegram, Pushover, Email/SMTP, MQTT, Apprise, and Webhook. Each channel has per-event filtering and customisable message templates. See [Notifications](Notifications.md).

### Notification Behaviour

Default notification mode, per-container overrides, and digest scheduling configuration.

### Registries

Credential management for private registries. Docker Hub rate limit status is displayed here. Credentials are applied automatically when pulling image metadata.

### Hooks

Lifecycle hook management. Only visible when `SENTINEL_HOOKS=true`. Toggle hook persistence to labels.

### Security

Authentication toggle, user management, create user, and Single Sign-On (OIDC) configuration. WebAuthn (passkey) settings are available from the Account page.

![Security Settings](images/10-settings-security.png)

### Appearance

Theme selector: Light, Dark, or Auto (follows OS preference). Stored per-browser.

### About

Running version, build date, uptime, Go runtime version, and memory statistics. Self-update trigger.

---

## Cluster Management

![Cluster](images/10-cluster.png)

Only visible when `SENTINEL_CLUSTER=true`. Manages enrolled Agent hosts.

| Column | Description |
| --- | --- |
| Host | Hostname registered at enrolment |
| Status | Online / Offline / Draining |
| Last Seen | Timestamp of last Agent heartbeat |
| Actions | Drain, Revoke, Remove |

- **Drain** — pauses update triggers for the host while keeping it enrolled
- **Revoke** — invalidates the host certificate; Agent must re-enrol
- **Remove** — deletes the host record entirely

Click **Generate Token** to produce a one-time enrolment token for a new Agent.

---

## Account

![Account](images/11-account.png)

| Section | Actions |
| --- | --- |
| Password | Change account password |
| Two-Factor Authentication | Enable/disable TOTP 2FA with QR code enrolment |
| Passkeys | Register new passkeys, delete existing ones |
| Sessions | View all active sessions; revoke individual sessions or all at once |
| API Tokens | Create and delete long-lived Bearer tokens for automation |
