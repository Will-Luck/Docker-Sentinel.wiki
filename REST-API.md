# REST API Reference

All Docker-Sentinel dashboard functionality is exposed as JSON REST endpoints. This page is the complete API reference.

## Authentication

When [authentication](Authentication) is enabled, all API endpoints require one of these methods:

| Method | How to Use |
|--------|-----------|
| **Session cookie** | Automatically set after successful login at `/login`. Include cookies in requests. |
| **API token** | Include `Authorization: Bearer <token>` header. Create tokens from Account page or `POST /api/auth/tokens`. |
| **No auth** | When `SENTINEL_AUTH_ENABLED=false`, all endpoints are accessible without authentication. |

Unauthenticated requests return `401 Unauthorized` when auth is enabled.

### CSRF Protection

All POST/PUT/DELETE requests require a CSRF token when using session (cookie) authentication:

1. Extract the CSRF token from the `X-CSRF-Token` response header or `sentinel_csrf` cookie
2. Include it in the `X-CSRF-Token` request header

Bearer token authentication bypasses CSRF checks.

## Containers

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/containers` | List all containers with policy, status, and registry info |
| `GET` | `/api/containers/{name}` | Container detail (history, snapshots, versions) |
| `GET` | `/api/containers/{name}/versions` | Available image versions from registry |
| `GET` | `/api/containers/{name}/row` | HTML partial for live SSE row update |
| `GET` | `/api/containers/{name}/ghcr` | GHCR alternative info for this container |
| `GET` | `/api/containers/{name}/notify-pref` | Per-container notification mode |
| `POST` | `/api/containers/{name}/policy` | Set policy override |
| `DELETE` | `/api/containers/{name}/policy` | Remove policy override (fall back to label) |
| `POST` | `/api/containers/{name}/rollback` | Rollback to last snapshot |
| `POST` | `/api/containers/{name}/restart` | Restart container |
| `POST` | `/api/containers/{name}/stop` | Stop container |
| `POST` | `/api/containers/{name}/start` | Start container |
| `POST` | `/api/containers/{name}/switch-ghcr` | Switch container image to GHCR alternative |
| `POST` | `/api/containers/{name}/notify-pref` | Set per-container notification mode |
| `POST` | `/api/check/{name}` | Manual registry check for single container |
| `POST` | `/api/update/{name}` | Trigger immediate update |
| `POST` | `/api/approve/{name}` | Approve queued update |
| `POST` | `/api/reject/{name}` | Reject queued update |
| `POST` | `/api/ignore/{name}` | Ignore this specific version (skip update) |
| `POST` | `/api/bulk/policy` | Bulk policy change for multiple containers |
| `POST` | `/api/scan` | Trigger a full scan immediately |

### Examples

**List containers:**

```bash
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/containers
```

```json
[
  {
    "id": "abc123",
    "name": "nginx",
    "image": "nginx:1.25.4",
    "policy": "auto",
    "state": "running",
    "maintenance": false,
    "stack": "webstack"
  }
]
```

**Set policy:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"policy": "manual"}' \
  https://sentinel.example.com/api/containers/nginx/policy
```

**Bulk policy change (preview first, then confirm):**

```bash
# Preview
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"containers": ["nginx", "redis"], "policy": "auto", "confirm": false}' \
  https://sentinel.example.com/api/bulk/policy

# Confirm
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"containers": ["nginx", "redis"], "policy": "auto", "confirm": true}' \
  https://sentinel.example.com/api/bulk/policy
```

**Trigger update:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/update/nginx
```

## Queue, History & Logs

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/queue` | List pending updates |
| `GET` | `/api/history` | Update history |
| `GET` | `/api/logs` | Activity log entries |
| `GET` | `/api/events` | SSE event stream (real-time updates) |
| `GET` | `/api/last-scan` | Timestamp of last completed scan |

### Examples

**Get update queue:**

```bash
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/queue
```

```json
[
  {
    "container_id": "abc123",
    "container_name": "postgres",
    "current_image": "postgres:16.1",
    "current_digest": "sha256:...",
    "remote_digest": "sha256:...",
    "detected_at": "2026-02-14T10:15:00Z",
    "newer_versions": ["16.2"],
    "resolved_current_version": "16.1",
    "resolved_target_version": "16.2"
  }
]
```

**Approve all pending updates:**

```bash
for name in $(curl -s -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/queue | jq -r '.[].container_name'); do
  curl -X POST -H "Authorization: Bearer <token>" \
    https://sentinel.example.com/api/approve/$name
done
```

## Settings

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/settings` | Current configuration |
| `POST` | `/api/settings/poll-interval` | Update poll interval at runtime |
| `POST` | `/api/settings/default-policy` | Set default policy at runtime |
| `POST` | `/api/settings/grace-period` | Set grace period at runtime |
| `POST` | `/api/settings/pause` | Pause or unpause the scheduler |
| `POST` | `/api/settings/filters` | Set container name filter patterns |
| `POST` | `/api/settings/stack-order` | Save custom stack ordering |
| `POST` | `/api/settings/latest-auto-update` | Toggle auto-update for `:latest` tags |

### Examples

**Set poll interval:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"interval": "12h"}' \
  https://sentinel.example.com/api/settings/poll-interval
```

```json
{
  "status": "ok",
  "interval": "12h",
  "message": "poll interval updated to 12h"
}
```

**Pause scanning:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"paused": true}' \
  https://sentinel.example.com/api/settings/pause
```

## Notifications

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/settings/notifications` | Get notification channels (secrets masked) |
| `PUT` | `/api/settings/notifications` | Save notification channels |
| `POST` | `/api/settings/notifications/test` | Send a test notification |
| `GET` | `/api/settings/notifications/event-types` | List available event types |
| `GET` | `/api/settings/digest` | Get digest scheduler config |
| `POST` | `/api/settings/digest` | Save digest config (mode, time, interval) |
| `GET` | `/api/settings/container-notify-prefs` | Get all per-container notification modes |
| `POST` | `/api/digest/trigger` | Trigger an immediate digest |
| `GET` | `/api/digest/banner` | Get pending updates for dashboard banner |
| `POST` | `/api/digest/banner/dismiss` | Dismiss the digest banner |
| `DELETE` | `/api/notify-states` | Clear all notification dedup state |

### Examples

**Save notification channels:**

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
      "event_types": ["update_available", "update_succeeded", "update_failed"]
    }
  ]' \
  https://sentinel.example.com/api/settings/notifications
```

**Configure digest schedule:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"digest_enabled": true, "digest_time": "09:00", "digest_interval": "24h", "default_notify_mode": "default"}' \
  https://sentinel.example.com/api/settings/digest
```

## Registry

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/settings/registries` | List registry credentials (secrets masked) |
| `PUT` | `/api/settings/registries` | Save registry credentials |
| `POST` | `/api/settings/registries/test` | Test a registry credential |
| `DELETE` | `/api/settings/registries/{id}` | Delete a registry credential |
| `GET` | `/api/ratelimits` | Docker Hub rate limit status |
| `GET` | `/api/ghcr/alternatives` | GHCR alternatives for all Docker Hub images |

### Examples

**Get rate limits:**

```bash
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/ratelimits
```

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

**Save registry credentials:**

```bash
curl -X PUT -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '[{"id": "dockerhub-1", "registry": "docker.io", "username": "myuser", "secret": "mypassword"}]' \
  https://sentinel.example.com/api/settings/registries
```

## About

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/about` | Version, uptime, runtime stats, integrations |

```json
{
  "version": "2.0.0",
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
    {"name": "Gotify", "type": "gotify"}
  ],
  "registries": ["docker.io", "ghcr.io"]
}
```

## Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/login` | Password login |
| `POST` | `/setup` | Initial admin account creation (first-run only) |
| `POST` | `/logout` | End session |
| `POST` | `/api/auth/change-password` | Change current user's password |
| `GET` | `/api/auth/sessions` | List active sessions |
| `DELETE` | `/api/auth/sessions/{token}` | Revoke a session |
| `DELETE` | `/api/auth/sessions` | Revoke all sessions |
| `POST` | `/api/auth/tokens` | Create API token |
| `DELETE` | `/api/auth/tokens/{id}` | Delete API token |
| `GET` | `/api/auth/me` | Current user info and permissions |
| `GET` | `/api/auth/users` | List all users (admin only) |
| `POST` | `/api/auth/users` | Create user (admin only) |
| `DELETE` | `/api/auth/users/{id}` | Delete user (admin only) |
| `POST` | `/api/auth/settings` | Update auth settings (admin only) |

### Examples

**Login:**

```bash
curl -X POST -c cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-password"}' \
  https://sentinel.example.com/login
```

**Create API token:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "CI/CD Token", "expires_in": "8760h"}' \
  https://sentinel.example.com/api/auth/tokens
```

```json
{
  "id": "token123",
  "name": "CI/CD Token",
  "token": "sent_abc123def456...",
  "created_at": "2026-02-14T10:45:00Z",
  "expires_at": "2027-02-14T10:45:00Z"
}
```

The full token value is only shown once during creation. Store it securely.

**Create user:**

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"username": "operator1", "password": "secure-password-here", "role": "operator"}' \
  https://sentinel.example.com/api/auth/users
```

## WebAuthn / Passkeys

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/auth/passkeys/available` | Check if passkey login is available |
| `POST` | `/api/auth/passkeys/login/begin` | Begin passkey authentication |
| `POST` | `/api/auth/passkeys/login/finish` | Complete passkey authentication |
| `POST` | `/api/auth/passkeys/register/begin` | Begin passkey registration |
| `POST` | `/api/auth/passkeys/register/finish` | Complete passkey registration |
| `GET` | `/api/auth/passkeys` | List registered passkeys |
| `DELETE` | `/api/auth/passkeys/{id}` | Delete a passkey |

### Example

**Check passkey availability:**

```bash
curl https://sentinel.example.com/api/auth/passkeys/available
```

```json
{
  "available": true,
  "rp_id": "sentinel.example.com"
}
```

## Self-Update

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/self-update` | Trigger self-update via ephemeral helper |

```bash
curl -X POST -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/self-update
```

```json
{
  "status": "started",
  "message": "Self-update initiated — Sentinel will restart shortly"
}
```

The container will be recreated and the connection will drop. Reconnect after 10-30 seconds.

## Observability

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/metrics` | Prometheus metrics (when `SENTINEL_METRICS=true`) |

See [Advanced Features](Advanced-Features#prometheus-metrics) for the full list of metrics.

## SSE Event Stream

The `/api/events` endpoint streams real-time updates using Server-Sent Events.

```bash
curl -H "Authorization: Bearer <token>" \
  -H "Accept: text/event-stream" \
  https://sentinel.example.com/api/events
```

**Event format:**

```
event: container_update
data: {"type":"container_update","container_name":"nginx","message":"Update complete: nginx","timestamp":"2026-02-14T10:30:45Z"}
```

**Event types:**

| Event | Description |
|-------|-------------|
| `connected` | Initial handshake (empty payload) |
| `container_update` | Container update started or completed |
| `container_state` | Container started, stopped, or restarted |
| `policy_change` | Container policy modified |
| `queue_change` | Update added to or removed from queue |
| `scan_complete` | Registry scan finished |

## Error Responses

All errors follow this format:

```json
{
  "error": "human-readable error message"
}
```

| Code | Meaning |
|------|---------|
| `400` | Bad Request -- invalid input or missing required field |
| `401` | Unauthorized -- authentication required or token invalid |
| `403` | Forbidden -- insufficient permissions |
| `404` | Not Found -- container or resource not found |
| `429` | Too Many Requests -- rate limit exceeded (login attempts) |
| `500` | Internal Server Error |

## Permission Model

| Role | Permissions |
|------|-------------|
| **Viewer** | `containers.view`, `settings.view`, `history.view`, `logs.view` |
| **Operator** | All viewer permissions + `containers.update`, `containers.approve`, `containers.rollback`, `containers.manage` |
| **Admin** | All permissions including `settings.modify` and `users.manage` |

## See Also

- [Authentication](Authentication) -- users, tokens, and TLS setup
- [Notifications](Notifications) -- notification channel configuration
- [Advanced Features](Advanced-Features) -- metrics endpoint details
- [Troubleshooting](Troubleshooting) -- API debugging
