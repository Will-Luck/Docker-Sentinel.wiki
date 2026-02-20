# REST API Reference

Base URL: `http(s)://<host>:<port>`

## Authentication

Two mechanisms are supported. Both are accepted on all authenticated endpoints.

| Mechanism | How to send |
|-----------|-------------|
| Session cookie | `sentinel_session` cookie set on login |
| Bearer token | `Authorization: Bearer <token>` header |

CSRF protection uses a double-submit cookie pattern. The server sets a `sentinel_csrf` cookie (not HttpOnly). Clients must echo the value in either an `X-CSRF-Token` header or a `csrf_token` form field. **Bearer token requests are CSRF-exempt.**

---

## Public Endpoints

No authentication required.

### Authentication

| Method | Path | Description |
|--------|------|-------------|
| GET | `/login` | Login page (HTML) |
| POST | `/login` | Authenticate with username and password |
| POST | `/logout` | Invalidate current session |
| GET | `/setup` | Setup wizard page (HTML; only available during first-run window) |
| POST | `/api/setup` | Submit setup wizard |

**POST /login** — JSON body:

```json
{
  "username": "string",
  "password": "string"
}
```

Returns a `Set-Cookie: sentinel_session=...` header on success.

**POST /api/setup** — JSON body:

```json
{
  "role": "server | agent",
  "username": "string",
  "password": "string",
  "default_policy": "auto | manual | ignore",
  "poll_interval": "30m",
  "cluster_enabled": false,
  "server_addr": "string",
  "enroll_token": "string",
  "host_name": "string"
}
```

### Passkeys (Public)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/passkeys/login/begin` | Begin WebAuthn authentication ceremony |
| POST | `/api/auth/passkeys/login/finish` | Complete WebAuthn authentication ceremony |
| GET | `/api/auth/passkeys/available` | Returns `{"available": true/false}` |

---

## Authenticated Endpoints

All endpoints below require a valid session or Bearer token.

---

### Account & Sessions

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/auth/me` | any | Current user info |
| POST | `/api/auth/change-password` | any | Change own password |
| GET | `/api/auth/sessions` | any | List active sessions |
| DELETE | `/api/auth/sessions/{token}` | any | Revoke a specific session |
| DELETE | `/api/auth/sessions` | any | Revoke all sessions |

**POST /api/auth/change-password** — JSON body:

```json
{
  "current_password": "string",
  "new_password": "string"
}
```

### API Tokens

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/auth/tokens` | any | Create a new API token |
| DELETE | `/api/auth/tokens/{id}` | any | Delete a token |

**POST /api/auth/tokens** — JSON body:

```json
{
  "name": "string"
}
```

Response includes the plaintext token (shown once only). The server stores only the SHA-256 hash.

### Passkeys

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/auth/passkeys/register/begin` | any | Begin registration ceremony |
| POST | `/api/auth/passkeys/register/finish` | any | Complete registration ceremony |
| GET | `/api/auth/passkeys` | any | List registered passkeys |
| DELETE | `/api/auth/passkeys/{id}` | any | Remove a passkey |

### User Management

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/auth/users` | `users.manage` | List all users |
| POST | `/api/auth/users` | `users.manage` | Create a user |
| DELETE | `/api/auth/users/{id}` | `users.manage` | Delete a user |
| POST | `/api/auth/settings` | `users.manage` | Update auth settings |

**POST /api/auth/users** — JSON body:

```json
{
  "username": "string",
  "password": "string",
  "role": "admin | operator | viewer"
}
```

---

### Containers

#### Read

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/containers` | `containers.view` | List all containers |
| GET | `/api/containers/{name}` | `containers.view` | Container detail |
| GET | `/api/containers/{name}/versions` | `containers.view` | Available image versions from registry |
| GET | `/api/containers/{name}/row` | `containers.view` | SSE HTML partial for a single row |
| GET | `/api/containers/{name}/ghcr` | `containers.view` | GHCR alternative image info |
| GET | `/api/containers/{name}/notify-pref` | `containers.view` | Per-container notification preference |
| GET | `/api/stats` | `containers.view` | Dashboard stat card counts |
| GET | `/api/events` | `containers.view` | SSE event stream |
| GET | `/api/queue` | `containers.view` | Pending update queue |
| GET | `/api/last-scan` | `containers.view` | Timestamp of last completed scan |

**GET /api/containers** response (array of):

```json
{
  "name": "string",
  "image": "string",
  "status": "running | exited | ...",
  "policy": "auto | manual | ignore",
  "update_available": true,
  "new_image": "string",
  "stack": "string"
}
```

#### Update Actions

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/update/{name}` | `containers.update` | Pull and apply update immediately |
| POST | `/api/check/{name}` | `containers.update` | Check a single container for updates |
| POST | `/api/scan` | `containers.update` | Trigger a full scan across all containers |
| POST | `/api/containers/{name}/switch-ghcr` | `containers.update` | Toggle between Docker Hub and GHCR source |

#### Approval Actions

Key format: `name` for standalone, `hostID::name` for cluster.

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/approve/{key}` | `containers.approve` | Approve a pending update |
| POST | `/api/reject/{key}` | `containers.approve` | Reject a pending update |
| POST | `/api/ignore/{key}` | `containers.approve` | Ignore this version permanently |

#### Rollback

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/containers/{name}/rollback` | `containers.rollback` | Roll back to previous snapshot |

#### Manage

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/containers/{name}/restart` | `containers.manage` | Restart container |
| POST | `/api/containers/{name}/stop` | `containers.manage` | Stop container |
| POST | `/api/containers/{name}/start` | `containers.manage` | Start container |
| POST | `/api/containers/{name}/policy` | `containers.manage` | Set policy for this container |
| DELETE | `/api/containers/{name}/policy` | `containers.manage` | Remove per-container policy override |
| POST | `/api/bulk/policy` | `containers.manage` | Set policy on multiple containers |

**POST /api/containers/{name}/policy** — JSON body:

```json
{
  "policy": "auto | manual | ignore"
}
```

**POST /api/bulk/policy** — JSON body:

```json
{
  "names": ["container1", "container2"],
  "policy": "auto | manual | ignore"
}
```

---

### Services (Swarm)

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/services` | `containers.view` | List all Swarm services |
| GET | `/api/services/{name}/detail` | `containers.view` | Service detail with tasks |
| POST | `/api/services/{name}/update` | `containers.update` | Update service image |
| POST | `/api/services/{name}/rollback` | `containers.rollback` | Roll back service |
| POST | `/api/services/{name}/scale` | `containers.manage` | Set replica count |

**POST /api/services/{name}/scale** — JSON body:

```json
{
  "replicas": 3
}
```

---

### Settings

GET endpoints require `settings.view`. POST endpoints require `settings.modify`.

#### Core Settings

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/settings` | All current settings |
| GET | `/api/about` | Version, uptime, runtime stats |
| POST | `/api/settings/poll-interval` | Set poll interval |
| POST | `/api/settings/default-policy` | Set default update policy |
| POST | `/api/settings/grace-period` | Set grace period |
| POST | `/api/settings/pause` | Pause or resume scanning |
| POST | `/api/settings/latest-auto-update` | Toggle auto-update for `:latest` tags |
| POST | `/api/settings/filters` | Set container name filters |
| POST | `/api/settings/stack-order` | Set stack display order |
| POST | `/api/settings/image-cleanup` | Toggle image cleanup after update |
| POST | `/api/settings/schedule` | Set cron schedule |
| POST | `/api/settings/hooks-enabled` | Enable or disable hooks |
| POST | `/api/settings/hooks-write-labels` | Toggle writing hook results to labels |
| POST | `/api/settings/dependency-aware` | Enable dependency-aware update ordering |
| POST | `/api/settings/rollback-policy` | Set automatic rollback policy |
| POST | `/api/settings/metrics` | Toggle Prometheus metrics endpoint |
| POST | `/api/settings/general` | Update miscellaneous general settings |
| POST | `/api/settings/switch-role` | Switch instance role (server/agent) |

#### Notifications

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/settings/notifications` | List notification channels |
| PUT | `/api/settings/notifications` | Create or update a notification channel |
| POST | `/api/settings/notifications/test` | Send a test notification |
| GET | `/api/settings/notifications/event-types` | List available event type identifiers |

#### Digest

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/settings/digest` | Digest settings |
| POST | `/api/settings/digest` | Update digest settings |
| POST | `/api/digest/trigger` | Trigger a digest send immediately |
| GET | `/api/digest/banner` | Get pending digest banner state |
| POST | `/api/digest/banner/dismiss` | Dismiss the digest banner |

#### Registries

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/settings/registries` | `settings.view` | List registry credentials |
| PUT | `/api/settings/registries` | `settings.modify` | Add or update registry credentials |
| POST | `/api/settings/registries/test` | `settings.modify` | Test registry credentials |
| DELETE | `/api/settings/registries/{id}` | `settings.modify` | Remove registry credentials |

#### Per-Container Notification Preferences

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/settings/container-notify-prefs` | `settings.view` | List all per-container notification overrides |
| POST | `/api/containers/{name}/notify-pref` | `settings.modify` | Set notification mode for a container |

#### Notify State

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| DELETE | `/api/notify-states` | `settings.modify` | Clear deduplication state (re-enables suppressed alerts) |

#### Self-Update

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/api/self-update` | `settings.modify` | Trigger self-update of Sentinel |

---

### Hooks

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/hooks/{container}` | `settings.view` | Get hooks for a container |
| POST | `/api/hooks/{container}` | `settings.modify` | Create or update a hook |
| DELETE | `/api/hooks/{container}/{phase}` | `settings.modify` | Delete a hook for a given phase |

Phase values: `pre`, `post`.

---

### Dependencies

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/deps` | `settings.view` | List all dependency definitions |
| GET | `/api/deps/{container}` | `settings.view` | Dependencies for a specific container |

---

### Cluster

All cluster endpoints require `settings.modify`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/cluster/hosts` | List enrolled Agent hosts |
| POST | `/api/cluster/enroll-token` | Generate a new enrolment token |
| DELETE | `/api/cluster/hosts/{id}` | Remove a host |
| POST | `/api/cluster/hosts/{id}/revoke` | Revoke the host's token |
| POST | `/api/cluster/hosts/{id}/drain` | Drain a host (pause updates on it) |
| GET | `/api/settings/cluster` | Cluster settings |
| POST | `/api/settings/cluster` | Update cluster settings |

---

### Logs & History

| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/api/logs` | `logs.view` | Activity log entries |
| GET | `/api/history` | `history.view` | Update history entries |

Both endpoints support query parameters for filtering and pagination (see response headers for total counts).

---

### Metrics

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/metrics` | none | Prometheus metrics |

Only available when `SENTINEL_METRICS=true` is set. Returns standard Go runtime metrics plus Sentinel-specific update counters.

---

## Error Responses

All error responses use JSON:

```json
{
  "error": "human-readable message"
}
```

Common HTTP status codes:

| Code | Meaning |
|------|---------|
| 400 | Bad request / validation failure |
| 401 | Not authenticated |
| 403 | Authenticated but insufficient permissions |
| 404 | Resource not found |
| 429 | Rate limited (login throttling) |
| 500 | Internal server error |
