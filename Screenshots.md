# Screenshots

Visual tour of Docker-Sentinel's web dashboard (v1.12.2).

## Login

Clean login page with username/password authentication.

![Login page](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/01-login.png)

## Dashboard

### Overview

The main dashboard shows summary cards (total containers, running count, pending updates, rate limit health) and a collapsible container table grouped by stack.

![Dashboard overview](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/02-dashboard-overview.png)

### Expanded View

Expanding the stack group reveals all containers with their image source badges (Hub, GHCR), version tags, update policy dropdowns, and running status.

![Dashboard expanded](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/03-dashboard-expanded.png)

## Container Detail

### Overview

Each container has a detail page showing the image, running state, container ID with copy button, and collapsible sections for policy, notifications, history, and snapshots.

![Container detail](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/04-container-detail.png)

### Update Policy

The Update Policy section uses radio cards with descriptions explaining each option: Auto (automatic updates), Manual (queued for approval), and Pinned (skip entirely).

![Container policy](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/05-container-policy.png)

## Pending Updates

Containers with a **manual** policy appear here when updates are detected, awaiting approval before being applied.

![Pending updates](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/06-pending-updates.png)

## Update History

Chronological record of all container updates, showing timing, outcome (success/failure), and duration.

![Update history](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/07-history.png)

## Activity Log

Audit trail of all dashboard actions: logins, scans, policy changes, and manual operations.

![Activity log](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/08-activity-log.png)

## Settings

### Scanning & Behaviour

Configure poll interval, default update policy, grace period, container filters, and the auto-update toggle for `:latest` containers.

![Settings - Scanning](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/09-settings-scanning.png)

### Registries

Auto-detected registries with rate limit usage, reset timers, and authentication status. Includes credential management and GHCR alternatives discovery.

![Settings - Registries](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/10-settings-registries.png)

### Security

Authentication settings, user management, and user creation with role-based access control (viewer, operator, admin).

![Settings - Security](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/11-settings-security.png)

### About

Instance information including version, Go runtime, uptime, scan statistics, configured integrations, and quick links to GitHub.

![Settings - About](https://raw.githubusercontent.com/wiki/Will-Luck/Docker-Sentinel/images/12-settings-about.png)
