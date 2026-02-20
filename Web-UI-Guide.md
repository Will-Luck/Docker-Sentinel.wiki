# Web UI Guide

Docker-Sentinel's web interface covers container management, update approval, settings, and cluster administration. This page walks through each section.

---

## First-Run Setup

On first launch, a guided wizard runs for up to 5 minutes. It collects role, credentials, and basic settings before allowing access.

### Step 1 — Role Selection

Choose whether this instance is a **Server** or an **Agent**. Server hosts the UI and controls containers directly. Agent connects to a remote Server in cluster mode.

![Setup role selection](images/01-setup-role.png)

### Step 2 — Account Creation

Create the initial admin account. Username and password are required (password: minimum 8 characters, must contain a letter and a digit).

![Account creation](images/02-setup-account.png)

### Step 3 — Server Settings

Configure the poll interval, default update policy, and (if cluster mode is enabled) the cluster join details or host name.

![Server settings](images/03-setup-server-settings.png)

### Step 4 — Complete

Setup is finalised and the wizard closes. The instance redirects to the login page.

---

## Login

Standard password authentication. Optionally, a registered passkey (WebAuthn) can be used instead of a password.

![Login](images/login.png)

| Field | Notes |
|-------|-------|
| Username | Case-sensitive |
| Password | bcrypt-verified |
| Passkey | Appears when at least one passkey is registered for the account; uses the platform authenticator |

---

## Dashboard

The main view. All containers (or Swarm services) are listed here with live status via Server-Sent Events (SSE).

![Dashboard](images/dashboard.png)

### Stat Cards

Four summary cards at the top show totals across all containers: running, stopped, updates available, and update-pending.

### Filter Pills

Clickable pills filter the list by state (running, exited, updating) or by update availability. Active filters combine.

### Stack Grouping

Containers are grouped by Docker Compose stack (derived from the `com.docker.compose.project` label) when stack order is enabled in Settings. Ungrouped containers appear at the bottom.

### Container Row

Each row shows:

| Column | Description |
|--------|-------------|
| Name | Container name; links to Container Detail |
| Image | Current image tag |
| Status | Running / Exited / Updating |
| Policy | Current update policy |
| Update | Available version if newer image found |
| Actions | Start / Stop / Restart / Rollback buttons |

### Bulk Policy Changes

Select multiple containers with the checkboxes and use the bulk action bar to set a shared update policy in one operation.

### Real-Time Updates

The SSE stream at `/api/events` pushes row HTML partials whenever container state or update status changes. No page reload required.

---

## Pending Updates

Containers with policy set to **manual** appear here when an update is detected. Updates waiting for approval are listed with current and available versions.

![Queue](images/queue.png)

| Action | Effect |
|--------|--------|
| Approve | Triggers immediate update pull and restart |
| Reject | Dismisses the pending update for this version |
| Ignore | Suppresses alerts for this version permanently |

The key used in API calls is `name` for standalone containers or `hostID::name` in cluster mode.

---

## Container Detail

Reached by clicking a container name on the Dashboard. Shows all per-container information and controls.

![Container Detail](images/container-detail.png)

### Sections

| Section | Content |
|---------|---------|
| Image Info | Current image, digest, registry source badge |
| Update History | Timestamped log of every update applied to this container |
| Snapshots | Point-in-time image snapshots used for rollback |
| Policy Override | Set a per-container policy distinct from the global default |
| Notification Mode | Override notification behaviour for this container only |
| GHCR Alternative | If a GHCR mirror is available, configure it here; registry source badge reflects which registry is active |

The **registry source badge** indicates whether the container is tracked via Docker Hub, GHCR, or a private registry.

---

## Service Detail (Swarm)

Available when Docker Swarm mode is active. Reached from the Dashboard by clicking a service name.

![Service Detail](images/service-detail.png)

| Section | Content |
|---------|---------|
| Tasks | All running tasks across nodes, with node name and status |
| Replica Count | Current vs desired replicas |
| Image Versions | Image tag running on each task |
| Scale Controls | Buttons to increase or decrease replica count |
| Update / Rollback | Trigger image update or roll back to previous spec |

---

## History

Full chronological log of every update Docker-Sentinel has applied, across all containers.

![History](images/history.png)

Each entry shows container name, old image, new image, timestamp, and outcome (success / failure).

---

## Logs

Searchable activity log covering all user and system actions. Includes the user who triggered each action.

![Logs](images/logs.png)

Use the search field to filter by container name, action type, or username. Useful for auditing who approved or triggered an update.

---

## Settings

Settings is divided into six tabs.

### Scanning & Behaviour

![Settings Scanning](images/settings-scanning.png)

| Setting | Description |
|---------|-------------|
| Poll interval | How often Sentinel checks registries for new images |
| Grace period | Delay between detecting an update and acting on it |
| Default policy | Fallback policy for containers without a label override |
| Container filters | Include/exclude containers by name patterns |
| Latest auto-update | Whether `:latest`-tagged containers are updated automatically |
| Image cleanup | Remove old images after a successful update |
| Cron schedule | Alternative to poll interval; run scans on a cron expression |
| Hooks | Enable pre/post update hook scripts |
| Dependency-aware | Respect container dependency order during updates |

### Notifications

![Notifications](images/settings-notifications.png)

Add, edit, test, and delete notification channels. Supported providers: Gotify, Slack, Discord, Ntfy, Telegram, Pushover, and generic webhook. Each channel has per-event filtering and a configurable notification mode. See [Notifications](Notifications.md) for full detail.

### Registries

![Registries](images/settings-registries.png)

Manage credentials for private registries. The panel displays current rate limit status for Docker Hub. Add credentials per registry host; they are used automatically when pulling image metadata.

### Appearance

![Appearance](images/settings-appearance.png)

Switch between **Light**, **Dark**, and **Auto** (follows OS preference) themes. Setting is stored per-browser.

### Security

![Security](images/settings-security.png)

| Sub-section | Description |
|-------------|-------------|
| User management | Create, list, and delete user accounts; assign roles |
| Session management | View active sessions; revoke individual or all sessions |
| API tokens | Generate long-lived Bearer tokens for automation |
| Passkeys | Register and remove WebAuthn passkeys per account |
| RBAC | Role assignments; built-in roles are Admin, Operator, Viewer |

### About

![About](images/settings-about.png)

Displays running version, build date, uptime, Go runtime version, and memory stats.

---

## Cluster

Shown when `SENTINEL_CLUSTER=true`. Manages connected Agent hosts.

![Cluster](images/cluster-two-hosts.png)

| Column | Description |
|--------|-------------|
| Host | Hostname registered at enrolment |
| Status | Online / Offline / Drained |
| Last Seen | Timestamp of last Agent heartbeat |
| Actions | Drain / Revoke / Remove |

**Drain** stops the host from receiving update triggers while keeping it enrolled. **Revoke** invalidates the enrolment token so the Agent must re-enrol. **Remove** deletes the host record entirely.

### Enrolment Token

![Enrollment token](images/cluster-enroll-token.png)

Click **Generate Token** to produce a one-time token. Paste it into the Agent's setup wizard or `SENTINEL_ENROLL_TOKEN` environment variable.

---

## Agent Dashboard

When running in Agent mode, the UI shows a simplified view: connection status, Server address, and local Agent settings. No container management controls are present; those live on the Server.

![Agent Dashboard](images/12-agent-dashboard.png)

| Field | Description |
|-------|-------------|
| Connection status | Connected / Disconnected / Reconnecting |
| Server address | The Server URL this Agent is enrolled with |
| Host name | The name this Agent registered under |
| Settings | Agent-specific settings (poll passthrough, local overrides) |
