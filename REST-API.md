# Docker-Sentinel REST API Reference

## Authentication

When authentication is enabled, all API endpoints require authentication via one of these methods:

- **Session cookie**: Automatically set after successful login at `/login`
- **Bearer token**: Include `Authorization: Bearer <token>` header (create tokens at `/api/auth/tokens`)

Unauthenticated requests return `401 Unauthorized` when auth is enabled.

All responses are JSON unless noted (HTML partials, SSE streams).

## Server-Sent Events (SSE)

The `/api/events` endpoint streams real-time updates using Server-Sent Events. Connect once and receive push notifications for container state changes, updates, policy changes, and queue modifications.

**Event format:**
```
event: <event-type>
data: <json-payload>

```

**Event types:**
- `connected` - Initial handshake event (empty payload)
- `container_update` - Container update started/completed
- `container_state` - Container started/stopped/restarted
- `policy_change` - Container policy modified
- `queue_change` - Update added/removed from queue
- `scan_complete` - Registry scan finished

**Example payload:**
```json
{
  "type": "container_update",
  "container_name": "gitea",
  "message": "Update complete: gitea",
  "timestamp": "2026-02-14T10:30:45Z"
}
```

## Containers

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/containers` | List all containers with policy, status, and registry info | containers.view |
| GET | `/api/containers/{name}` | Container detail (history, snapshots, versions) | containers.view |
| GET | `/api/containers/{name}/versions` | Available image versions from registry | containers.view |
| GET | `/api/containers/{name}/row` | HTML partial for live SSE row update | containers.view |
| GET | `/api/containers/{name}/ghcr` | GHCR alternative info for this container | containers.view |
| GET | `/api/containers/{name}/notify-pref` | Per-container notification mode | settings.view |
| POST | `/api/containers/{name}/policy` | Set policy override. Body: `{"policy": "auto\|manual\|pinned"}` | containers.manage |
| DELETE | `/api/containers/{name}/policy` | Remove policy override (fall back to label) | containers.manage |
| POST | `/api/containers/{name}/rollback` | Rollback to last snapshot | containers.rollback |
| POST | `/api/containers/{name}/restart` | Restart container | containers.manage |
| POST | `/api/containers/{name}/stop` | Stop container | containers.manage |
| POST | `/api/containers/{name}/start` | Start container | containers.manage |
| POST | `/api/containers/{name}/switch-ghcr` | Switch image to GHCR alternative | containers.update |
| POST | `/api/containers/{name}/notify-pref` | Set notification mode. Body: `{"mode": "default\|every_scan\|digest_only\|muted"}` | settings.modify |
| POST | `/api/check/{name}` | Manual registry check for single container | containers.update |
| POST | `/api/update/{name}` | Trigger immediate update | containers.update |
| POST | `/api/approve/{name}` | Approve queued update | containers.approve |
| POST | `/api/reject/{name}` | Reject queued update | containers.approve |
| POST | `/api/ignore/{name}` | Ignore this version (skip update) | containers.approve |
| POST | `/api/bulk/policy` | Bulk policy change. Body: `{"containers": [...], "policy": "...", "confirm": true}` | containers.manage |
| POST | `/api/scan` | Trigger full scan immediately | containers.update |

**Example: List containers**
```bash
curl -H "Authorization: Bearer <token>" https://sentinel.example.com/api/containers
```

**Response:**
```json
[
  {
    "id": "abc123",
    "name": "gitea",
    "image": "gitea/gitea:1.21.5",
    "policy": "manual",
    "state": "running",
    "maintenance": false,
    "stack": "gitea"
  }
]
```

**Example: Bulk policy change (preview mode)**
```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"containers": ["gitea", "nginx"], "policy": "auto", "confirm": false}' \
  https://sentinel.example.com/api/bulk/policy
```

**Response:**
```json
{
  "mode": "preview",
  "changes": [
    {"name": "gitea", "from": "manual", "to": "auto"}
  ],
  "blocked": [],
  "unchanged": [
    {"name": "nginx", "reason": "already auto"}
  ]
}
```

## Queue, History & Logs

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/queue` | List pending updates | containers.view |
| GET | `/api/history` | Update history (last 100 records) | history.view |
| GET | `/api/logs` | Activity log entries (last 200) | logs.view |
| GET | `/api/events` | SSE event stream (real-time updates) | containers.view |
| GET | `/api/last-scan` | Timestamp of last completed scan | containers.view |

**Example: Get queue**
```bash
curl -H "Authorization: Bearer <token>" https://sentinel.example.com/api/queue
```

**Response:**
```json
[
  {
    "container_id": "abc123",
    "container_name": "gitea",
    "current_image": "gitea/gitea:1.21.4",
    "current_digest": "sha256:...",
    "remote_digest": "sha256:...",
    "detected_at": "2026-02-14T10:15:00Z",
    "newer_versions": ["1.21.5"],
    "resolved_current_version": "1.21.4",
    "resolved_target_version": "1.21.5"
  }
]
```

## Settings

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/settings` | Current configuration | settings.view |
| POST | `/api/settings/poll-interval` | Update poll interval. Body: `{"interval": "6h"}` | settings.modify |
| POST | `/api/settings/default-policy` | Set default policy. Body: `{"policy": "manual"}` | settings.modify |
| POST | `/api/settings/grace-period` | Set grace period. Body: `{"period": "30s"}` | settings.modify |
| POST | `/api/settings/pause` | Pause/unpause scheduler. Body: `{"paused": true}` | settings.modify |
| POST | `/api/settings/filters` | Set container name filters. Body: `{"patterns": [...]}` | settings.modify |
| POST | `/api/settings/stack-order` | Save custom stack ordering | settings.modify |
| POST | `/api/settings/latest-auto-update` | Toggle :latest auto-update. Body: `{"enabled": true}` | settings.modify |

**Example: Set poll interval**
```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"interval": "12h"}' \
  https://sentinel.example.com/api/settings/poll-interval
```

**Response:**
```json
{
  "status": "ok",
  "interval": "12h",
  "message": "poll interval updated to 12h"
}
```

## Notifications

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/settings/notifications` | Get notification channels (secrets masked) | settings.view |
| PUT | `/api/settings/notifications` | Save notification channels | settings.modify |
| POST | `/api/settings/notifications/test` | Send test notification. Body: `{"id": "channel-id"}` (optional) | settings.modify |
| GET | `/api/settings/notifications/event-types` | List available event types | settings.view |
| GET | `/api/settings/digest` | Get digest scheduler config | settings.view |
| POST | `/api/settings/digest` | Save digest config. Body: `{"digest_enabled": true, "digest_time": "09:00", "digest_interval": "24h", "default_notify_mode": "default"}` | settings.modify |
| GET | `/api/settings/container-notify-prefs` | All per-container notification modes | settings.view |
| POST | `/api/digest/trigger` | Trigger immediate digest | settings.modify |
| GET | `/api/digest/banner` | Pending updates for banner | containers.view |
| POST | `/api/digest/banner/dismiss` | Dismiss digest banner | containers.view |
| DELETE | `/api/notify-states` | Clear all notification dedup state | settings.modify |

**Example: Save notification channels**
```bash
curl -X PUT -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "id": "gotify-1",
      "name": "Gotify",
      "type": "gotify",
      "enabled": true,
      "settings": {
        "url": "https://gotify.example.com",
        "token": "AbC123..."
      },
      "event_types": ["update_available", "update_success", "update_failed"]
    }
  ]' \
  https://sentinel.example.com/api/settings/notifications
```

**Response:**
```json
{
  "status": "ok",
  "message": "notification settings saved"
}
```

## Registry

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/settings/registries` | List registry credentials (secrets masked) | settings.view |
| PUT | `/api/settings/registries` | Save registry credentials | settings.modify |
| POST | `/api/settings/registries/test` | Test a registry credential. Body: `{"id": "...", "registry": "docker.io", "username": "...", "secret": "..."}` | settings.modify |
| DELETE | `/api/settings/registries/{id}` | Delete a registry credential | settings.modify |
| GET | `/api/ratelimits` | Docker Hub rate limit status | containers.view |
| GET | `/api/ghcr/alternatives` | GHCR alternatives for all Docker Hub images | containers.view |

**Example: Get rate limits**
```bash
curl -H "Authorization: Bearer <token>" https://sentinel.example.com/api/ratelimits
```

**Response:**
```json
{
  "health": "ok",
  "registries": [
    {
      "registry": "docker.io",
      "limit": 200,
      "remaining": 187,
      "reset_at": "2026-02-14T11:00:00Z",
      "is_auth": true,
      "has_limits": true,
      "container_count": 12,
      "last_updated": "2026-02-14T10:30:00Z"
    }
  ]
}
```

**Example: Save registry credentials**
```bash
curl -X PUT -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "id": "dockerhub-1",
      "registry": "docker.io",
      "username": "myuser",
      "secret": "mypassword"
    }
  ]' \
  https://sentinel.example.com/api/settings/registries
```

**Response:**
```json
{
  "status": "ok",
  "message": "registry credentials saved"
}
```

## About

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/about` | Version, uptime, runtime stats, integrations | settings.view |

**Example response:**
```json
{
  "version": "1.2.1",
  "go_version": "go1.24.13",
  "data_directory": "/data",
  "uptime": "5d 3h 12m",
  "started_at": "2026-02-09T07:18:00Z",
  "poll_interval": "6h",
  "last_scan": "2026-02-14T10:00:00Z",
  "containers": 23,
  "updates_applied": 47,
  "snapshots": 89,
  "channels": [
    {"name": "Gotify", "type": "gotify"},
    {"name": "Webhook", "type": "webhook"}
  ],
  "registries": ["docker.io", "ghcr.io"]
}
```

## Authentication

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| POST | `/login` | Password login. Body (form or JSON): `{"username": "...", "password": "..."}` | public |
| POST | `/setup` | Initial admin account creation (first-run only). Body: `{"username": "...", "password": "..."}` | public |
| POST | `/logout` | End session | authenticated |
| POST | `/api/auth/change-password` | Change password. Body: `{"old_password": "...", "new_password": "..."}` | authenticated |
| GET | `/api/auth/sessions` | List active sessions | authenticated |
| DELETE | `/api/auth/sessions/{token}` | Revoke session | authenticated |
| DELETE | `/api/auth/sessions` | Revoke all sessions | authenticated |
| POST | `/api/auth/tokens` | Create API token. Body: `{"name": "...", "expires_in": "720h"}` | authenticated |
| DELETE | `/api/auth/tokens/{id}` | Delete API token | authenticated |
| GET | `/api/auth/me` | Current user info | authenticated |
| GET | `/api/auth/users` | List users | users.manage |
| POST | `/api/auth/users` | Create user. Body: `{"username": "...", "password": "...", "role": "admin\|operator\|viewer"}` | users.manage |
| DELETE | `/api/auth/users/{id}` | Delete user | users.manage |
| POST | `/api/auth/settings` | Update auth settings. Body: `{"session_lifetime": "168h", "max_sessions_per_user": 5}` | users.manage |

**Example: Create API token**
```bash
curl -X POST -H "Authorization: Bearer <existing-token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "CI/CD Token", "expires_in": "8760h"}' \
  https://sentinel.example.com/api/auth/tokens
```

**Response:**
```json
{
  "id": "token123",
  "name": "CI/CD Token",
  "token": "sent_abc123def456...",
  "created_at": "2026-02-14T10:45:00Z",
  "expires_at": "2027-02-14T10:45:00Z"
}
```

**Note:** The full token value is only shown once during creation. Store it securely.

## WebAuthn / Passkeys

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/auth/passkeys/available` | Check passkey availability | public |
| POST | `/api/auth/passkeys/login/begin` | Begin passkey auth. Body: `{"username": "..."}` | public |
| POST | `/api/auth/passkeys/login/finish` | Complete passkey auth. Body: WebAuthn credential response | public |
| POST | `/api/auth/passkeys/register/begin` | Begin passkey registration | authenticated |
| POST | `/api/auth/passkeys/register/finish` | Complete passkey registration. Body: WebAuthn credential response | authenticated |
| GET | `/api/auth/passkeys` | List registered passkeys | authenticated |
| DELETE | `/api/auth/passkeys/{id}` | Delete passkey | authenticated |

**Example: Check passkey availability**
```bash
curl https://sentinel.example.com/api/auth/passkeys/available
```

**Response:**
```json
{
  "available": true,
  "rp_id": "sentinel.example.com"
}
```

## Self-Update

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| POST | `/api/self-update` | Trigger self-update (pulls latest image, recreates container) | settings.modify |

**Example:**
```bash
curl -X POST -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/self-update
```

**Response:**
```json
{
  "status": "started",
  "message": "Self-update initiated — Sentinel will restart shortly"
}
```

**Note:** The container will be recreated and the connection will drop. Reconnect after 10-30 seconds.

## Permission Model

Docker-Sentinel uses role-based access control with these permission levels:

| Permission | Description |
|------------|-------------|
| `containers.view` | View container list, queue, SSE events |
| `containers.update` | Trigger manual updates and scans |
| `containers.approve` | Approve/reject/ignore queued updates |
| `containers.rollback` | Rollback to snapshots |
| `containers.manage` | Restart/stop/start containers, change policies |
| `settings.view` | View settings, notifications, registries |
| `settings.modify` | Modify all settings |
| `history.view` | View update history |
| `logs.view` | View activity logs |
| `users.manage` | Create/delete users, manage auth settings |

**Roles:**

| Role | Permissions |
|------|-------------|
| `viewer` | containers.view, settings.view, history.view, logs.view |
| `operator` | All viewer permissions + containers.update, containers.approve, containers.manage |
| `admin` | All permissions |

## Error Responses

All error responses follow this format:

```json
{
  "error": "human-readable error message"
}
```

**Common HTTP status codes:**

| Code | Meaning |
|------|---------|
| `400` | Bad Request - invalid input or missing required field |
| `401` | Unauthorized - authentication required or token invalid |
| `403` | Forbidden - insufficient permissions or protected resource (e.g., self-protection) |
| `404` | Not Found - container, credential, or resource not found |
| `429` | Too Many Requests - rate limit exceeded (login attempts) |
| `500` | Internal Server Error - server-side failure |
| `502` | Bad Gateway - registry check failed |
| `503` | Service Unavailable - dependency not available |

## Rate Limiting

Login attempts are rate-limited to prevent brute-force attacks:

- 5 failed attempts trigger a temporary account lock (5 minutes)
- After 10 failed attempts, lock duration increases exponentially
- Successful login resets the failure counter

## CSRF Protection

All POST/PUT/DELETE requests require a CSRF token when using session authentication:

1. Extract the CSRF token from the `X-CSRF-Token` cookie
2. Include it in the `X-CSRF-Token` request header

Bearer token authentication bypasses CSRF checks.

## CORS

Docker-Sentinel does not set CORS headers. Deploy behind a reverse proxy (Nginx, Traefik, Caddy) if cross-origin access is needed.

## TLS

Docker-Sentinel supports built-in TLS when started with `--tls-cert` and `--tls-key` flags. For production deployments, use a reverse proxy with automatic certificate management (Caddy, Traefik with Let's Encrypt).

## Examples

**Monitor updates via SSE:**
```bash
curl -H "Authorization: Bearer <token>" \
  -H "Accept: text/event-stream" \
  https://sentinel.example.com/api/events
```

**Approve all pending updates:**
```bash
for name in $(curl -s -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/queue | jq -r '.[].container_name'); do
  curl -X POST -H "Authorization: Bearer <token>" \
    https://sentinel.example.com/api/approve/$name
done
```

**Set all containers to auto-update:**
```bash
CONTAINERS=$(curl -s -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/containers | jq -r '.[].name')

curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d "{\"containers\": $(echo $CONTAINERS | jq -R 'split("\n")'), \"policy\": \"auto\", \"confirm\": true}" \
  https://sentinel.example.com/api/bulk/policy
```
