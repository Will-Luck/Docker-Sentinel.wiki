# Screenshots

Visual tour of Docker-Sentinel's web dashboard.

## Login

![Login page](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/login.png)

Clean login page with animated background. Supports password and WebAuthn/passkey authentication.

## Dashboard

![Dashboard overview](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/dashboard-overview.png)

The main dashboard shows stat cards (Total, Running, Updates Pending, Rate Limits), filter pills, and container stacks in a collapsible accordion layout.

![Dashboard expanded](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/dashboard-expanded.png)

Expanding a stack reveals individual containers with registry source badges (Hub, GHCR, LSCR, Gitea), version arrows for available updates, and quick-action buttons.

## Container Detail

![Container detail](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/container-detail.png)

Each container has a dedicated detail page with collapsible sections for update policy, snapshot history, and container controls (start, stop, restart, rollback).

![Container detail expanded](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/container-detail-expanded.png)

The Update Policy section uses radio cards to set per-container behaviour: Auto, Manual, or Pinned.

## Pending Updates

![Pending updates queue](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/queue.png)

The queue page lists containers with available updates. Each item shows current and available versions with Approve, Ignore, and Reject buttons. Bulk actions are available via the header checkboxes.

## Update History

![Update history](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/history.png)

Chronological table of all update attempts showing container name, outcome (Success/Rollback), and duration. Click any row to view the full snapshot that was captured before the update.

## Activity Log

![Activity log](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/logs.png)

Complete audit trail of all dashboard actions: logins, policy changes, manual scans, container start/stop, GHCR switches, and approval decisions. Each entry is typed and colour-coded.

## Settings

### Scanning & Behaviour

![Settings - Scanning](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/settings-scanning.png)

Configure poll interval, default policy, grace period, pause scanning, and container exclusion filters.

### Registries

![Settings - Registries](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/settings-registries.png)

Auto-discovered registries with rate limit tracking, credential management, and GHCR alternative detection.

### Security

![Settings - Security](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/settings-security.png)

Authentication configuration, user management (multi-user RBAC with viewer/operator/admin roles), and user creation.

### About

![Settings - About](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/settings-about.png)

Instance info (version, Go version, uptime), runtime stats (poll interval, containers monitored, updates applied, snapshots stored), active integrations, and quick links to GitHub.
