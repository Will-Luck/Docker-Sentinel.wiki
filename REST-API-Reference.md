# REST API Reference

Base URL: `http(s)://<host>:<port>`

---

## Authentication

### Session Cookie

Login via `POST /login` sets a `sentinel_session` cookie. Include it on all subsequent requests.

### API Tokens

Generate tokens in the Account page or via `POST /api/auth/tokens`. Send as:

```http
Authorization: Bearer stk_...
```

Token requests are **CSRF-exempt**.

### CSRF Protection

Session-authenticated requests must include a CSRF token. The server sets a `sentinel_csrf` cookie (not HttpOnly). Echo its value in the request header:

```http
X-CSRF-Token: <value of sentinel_csrf cookie>
```

### Permissions

10 granular permissions are grouped into 3 built-in roles:

| Permission | Admin | Operator | Viewer |
| --- | --- | --- | --- |
| `containers.view` | yes | yes | yes |
| `containers.update` | yes | yes | no |
| `containers.manage` | yes | yes | no |
| `containers.approve` | yes | yes | no |
| `containers.rollback` | yes | yes | no |
| `history.view` | yes | yes | yes |
| `logs.view` | yes | yes | yes |
| `settings.view` | yes | yes | no |
| `settings.modify` | yes | no | no |
| `users.manage` | yes | no | no |

---

## Public Endpoints

No authentication required.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/login` | Login page |
| `POST` | `/login` | Submit login |
| `GET` | `/setup` | Setup wizard |
| `POST` | `/setup` | Complete setup |
| `POST` | `/logout` | End session |
| `GET` | `/logout` | End session (redirect) |
| `POST` | `/api/auth/passkeys/login/begin` | Begin passkey authentication |
| `POST` | `/api/auth/passkeys/login/finish` | Complete passkey authentication |
| `GET` | `/api/auth/passkeys/available` | Check whether passkey login is available |

---

## Containers

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/containers` | `containers.view` | List all containers |
| `GET` | `/api/containers/{name}` | `containers.view` | Container detail |
| `GET` | `/api/containers/{name}/versions` | `containers.view` | Available image versions from registry |
| `GET` | `/api/containers/{name}/row` | `containers.view` | HTML partial for SSE row update |
| `GET` | `/api/containers/{name}/ghcr` | `containers.view` | GHCR alternative image info |
| `GET` | `/api/containers/{name}/notify-pref` | `settings.view` | Per-container notification mode |
| `GET` | `/api/containers/{name}/logs` | `containers.view` | Tail container logs (`?lines=100`) |
| `GET` | `/api/stats` | `containers.view` | Dashboard stat card counts |
| `GET` | `/api/events` | `containers.view` | SSE event stream |
| `GET` | `/api/last-scan` | `containers.view` | Timestamp of last completed scan |
| `POST` | `/api/update/{name}` | `containers.update` | Trigger immediate update |
| `POST` | `/api/check/{name}` | `containers.update` | Manual registry check for one container |
| `POST` | `/api/scan` | `containers.update` | Trigger full scan across all containers |
| `POST` | `/api/containers/{name}/switch-ghcr` | `containers.update` | Switch between Docker Hub and GHCR source |
| `POST` | `/api/approve/{key}` | `containers.approve` | Approve queued update |
| `POST` | `/api/reject/{key}` | `containers.approve` | Reject queued update |
| `POST` | `/api/ignore/{key}` | `containers.approve` | Ignore this version permanently |
| `POST` | `/api/containers/{name}/rollback` | `containers.rollback` | Roll back to snapshot |
| `POST` | `/api/containers/{name}/restart` | `containers.manage` | Restart container |
| `POST` | `/api/containers/{name}/stop` | `containers.manage` | Stop container |
| `POST` | `/api/containers/{name}/start` | `containers.manage` | Start container |
| `POST` | `/api/containers/{name}/policy` | `containers.manage` | Set policy override |
| `DELETE` | `/api/containers/{name}/policy` | `containers.manage` | Remove policy override |
| `POST` | `/api/bulk/policy` | `containers.manage` | Bulk policy change |

Queue key format: `name` for standalone containers, `hostID::name` in cluster mode.

---

## Queue, History & Logs

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/queue` | `containers.view` | List pending updates |
| `GET` | `/api/history` | `history.view` | Update history |
| `GET` | `/api/history/export` | `history.view` | Export history as CSV or JSON (`?format=csv` or `json`) |
| `GET` | `/api/logs` | `logs.view` | Activity log entries |

---

## Images

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/images` | `containers.view` | List all Docker images with usage info |
| `DELETE` | `/api/images/{id}` | `containers.manage` | Remove a Docker image |
| `POST` | `/api/images/prune` | `containers.manage` | Prune dangling (unused, untagged) images |

---

## Settings

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/settings` | `settings.view` | Current configuration |
| `POST` | `/api/settings/poll-interval` | `settings.modify` | Update poll interval |
| `POST` | `/api/settings/default-policy` | `settings.modify` | Set default policy |
| `POST` | `/api/settings/grace-period` | `settings.modify` | Set grace period |
| `POST` | `/api/settings/pause` | `settings.modify` | Pause/unpause scheduler |
| `POST` | `/api/settings/filters` | `settings.modify` | Set container filters |
| `POST` | `/api/settings/stack-order` | `settings.modify` | Save stack display order |
| `POST` | `/api/settings/latest-auto-update` | `settings.modify` | Toggle `:latest` auto-update |
| `POST` | `/api/settings/image-cleanup` | `settings.modify` | Toggle image cleanup after update |
| `POST` | `/api/settings/schedule` | `settings.modify` | Set cron schedule |
| `POST` | `/api/settings/hooks-enabled` | `settings.modify` | Toggle hooks |
| `POST` | `/api/settings/hooks-write-labels` | `settings.modify` | Toggle hook label persistence |
| `POST` | `/api/settings/dependency-aware` | `settings.modify` | Toggle dependency-aware update ordering |
| `POST` | `/api/settings/rollback-policy` | `settings.modify` | Set post-rollback policy |
| `POST` | `/api/settings/general` | `settings.modify` | Save a general setting by key |
| `POST` | `/api/settings/switch-role` | `settings.modify` | Switch server/agent mode |
| `POST` | `/api/settings/metrics` | `settings.modify` | Toggle Prometheus metrics |
| `GET` | `/api/settings/export` | `settings.view` | Export full configuration |
| `POST` | `/api/settings/import` | `settings.modify` | Import configuration (merge semantics) |

---

## Notifications

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/settings/notifications` | `settings.view` | List channels (secrets masked) |
| `PUT` | `/api/settings/notifications` | `settings.modify` | Save channels |
| `POST` | `/api/settings/notifications/test` | `settings.modify` | Send test notification |
| `GET` | `/api/settings/notifications/event-types` | `settings.view` | List available event types |
| `GET` | `/api/settings/digest` | `settings.view` | Get digest configuration |
| `POST` | `/api/settings/digest` | `settings.modify` | Save digest configuration |
| `GET` | `/api/settings/container-notify-prefs` | `settings.view` | All per-container notification modes |
| `POST` | `/api/containers/{name}/notify-pref` | `settings.modify` | Set per-container notification mode |
| `POST` | `/api/digest/trigger` | `settings.modify` | Trigger immediate digest send |
| `GET` | `/api/digest/banner` | `containers.view` | Pending updates banner state |
| `POST` | `/api/digest/banner/dismiss` | `containers.view` | Dismiss banner |
| `DELETE` | `/api/notify-states` | `settings.modify` | Clear deduplication state |

---

## Registry

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/settings/registries` | `settings.view` | List credentials |
| `PUT` | `/api/settings/registries` | `settings.modify` | Save credentials |
| `POST` | `/api/settings/registries/test` | `settings.modify` | Test a credential |
| `DELETE` | `/api/settings/registries/{id}` | `settings.modify` | Delete a credential |
| `GET` | `/api/ratelimits` | `containers.view` | Docker Hub rate limit status |
| `GET` | `/api/ghcr/alternatives` | `containers.view` | Known GHCR alternatives |

---

## Users & Sessions

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/change-password` | `auth_required` | Change own password |
| `GET` | `/api/auth/sessions` | `auth_required` | List active sessions |
| `DELETE` | `/api/auth/sessions/{token}` | `auth_required` | Revoke a session |
| `DELETE` | `/api/auth/sessions` | `auth_required` | Revoke all sessions |
| `POST` | `/api/auth/tokens` | `auth_required` | Create API token |
| `DELETE` | `/api/auth/tokens/{id}` | `auth_required` | Delete API token |
| `GET` | `/api/auth/me` | `auth_required` | Current user info |
| `POST` | `/api/auth/passkeys/register/begin` | `auth_required` | Begin passkey registration |
| `POST` | `/api/auth/passkeys/register/finish` | `auth_required` | Complete passkey registration |
| `GET` | `/api/auth/passkeys` | `auth_required` | List registered passkeys |
| `DELETE` | `/api/auth/passkeys/{id}` | `auth_required` | Delete a passkey |
| `GET` | `/api/auth/users` | `users.manage` | List users |
| `POST` | `/api/auth/users` | `users.manage` | Create user |
| `DELETE` | `/api/auth/users/{id}` | `users.manage` | Delete user |
| `POST` | `/api/auth/settings` | `users.manage` | Update auth settings |

---

## Hooks

Require `SENTINEL_HOOKS=true`. Phase values: `pre`, `post`.

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/hooks/{container}` | `settings.view` | List hooks for a container |
| `POST` | `/api/hooks/{container}` | `settings.modify` | Create or update a hook |
| `DELETE` | `/api/hooks/{container}/{phase}` | `settings.modify` | Delete a hook phase |

---

## Cluster

All cluster endpoints require `settings.modify`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/cluster/hosts` | List enrolled Agent hosts |
| `POST` | `/api/cluster/enroll-token` | Generate an enrolment token |
| `DELETE` | `/api/cluster/hosts/{id}` | Remove a host |
| `POST` | `/api/cluster/hosts/{id}/revoke` | Revoke host certificate |
| `POST` | `/api/cluster/hosts/{id}/drain` | Drain a host |
| `POST` | `/api/cluster/update/{host}/{name}` | Trigger remote container update |
| `POST` | `/api/cluster/approve/{host}/{name}` | Approve remote queued update |
| `GET` | `/api/settings/cluster` | Cluster settings |
| `POST` | `/api/settings/cluster` | Save cluster settings |

---

## Services (Swarm)

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/services` | `containers.view` | List Swarm services |
| `GET` | `/api/services/{name}/detail` | `containers.view` | Service detail with tasks |
| `POST` | `/api/services/{name}/update` | `containers.update` | Update service image |
| `POST` | `/api/services/{name}/rollback` | `containers.rollback` | Roll back service |
| `POST` | `/api/services/{name}/scale` | `containers.manage` | Scale service replica count |

---

## Dependencies

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `GET` | `/api/deps` | `containers.view` | Full dependency graph |
| `GET` | `/api/deps/{container}` | `containers.view` | Dependencies for one container |

---

## Observability

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/metrics` | none | Prometheus metrics |

Only available when `SENTINEL_METRICS=true`.

---

## Self-Update, Webhook & About

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| `POST` | `/api/self-update` | `settings.modify` | Trigger Sentinel self-update |
| `POST` | `/api/webhook` | (token-based) | Inbound webhook for CI/CD update signals (Docker Hub, GHCR, generic JSON) |
| `GET` | `/api/about` | `settings.view` | Version, uptime, runtime stats |

---

## Error Responses

All errors return JSON:

```json
{
  "error": "human-readable message"
}
```

| Code | Meaning |
| --- | --- |
| `400` | Bad request / validation failure |
| `401` | Not authenticated |
| `403` | Authenticated but insufficient permissions |
| `404` | Resource not found |
| `429` | Rate limited |
| `500` | Internal server error |
