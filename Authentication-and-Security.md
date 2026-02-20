# Authentication and Security

---

## First-Run Setup

On first start, Sentinel opens a 5-minute setup window. During this window the `/setup` page is accessible without authentication. Once the wizard is completed (or the window expires) the endpoint is permanently disabled.

---

## Password Authentication

| Property | Detail |
|----------|--------|
| Hashing | bcrypt |
| Minimum length | 8 characters |
| Complexity | Must contain at least one letter and one digit |
| Username | Case-sensitive |

Passwords are never stored in plaintext. bcrypt cost is fixed at the library default.

---

## WebAuthn / Passkeys

Passkey support is opt-in and requires three environment variables:

| Variable | Purpose | Example |
|----------|---------|---------|
| `SENTINEL_WEBAUTHN_RPID` | Relying Party ID — must match the host serving the UI | `sentinel.example.com` |
| `SENTINEL_WEBAUTHN_ORIGINS` | Comma-separated allowed origins | `https://sentinel.example.com` |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | Human-readable site name shown in authenticator prompts | `Docker Sentinel` |

When at least one passkey is registered, a **Use passkey** option appears on the login page. Multiple passkeys can be registered per account. Registration and deletion are managed from Settings > Security.

The availability endpoint (`GET /api/auth/passkeys/available`) is public and returns `{"available": true}` when passkeys are configured server-side.

---

## Sessions

| Property | Detail |
|----------|--------|
| Token format | 64-character lowercase hex string |
| Generation | `crypto/rand` |
| Storage | BoltDB |
| Default expiry | 720 hours (30 days) |
| Expiry override | `SENTINEL_SESSION_EXPIRY` (e.g. `168h`) |
| Cookie name | `sentinel_session` |
| Cookie flags | HttpOnly, SameSite=Lax |
| Secure flag | Set when `SENTINEL_COOKIE_SECURE=true` |

Sessions are listed and revocable individually or in bulk via the Security tab or the API.

---

## API Tokens

Long-lived tokens for automation and scripting.

| Property | Detail |
|----------|--------|
| Storage | SHA-256 hash only; plaintext shown once at creation |
| Transport | `Authorization: Bearer <token>` header |
| CSRF | Exempt — no CSRF token required |
| Scope | Inherits the creating user's role/permissions |

Tokens do not expire by default. Delete unused tokens from Settings > Security.

---

## CSRF Protection

Sentinel uses the double-submit cookie pattern.

| Component | Detail |
|-----------|--------|
| Cookie name | `sentinel_csrf` |
| Cookie flags | Not HttpOnly (JavaScript must be able to read it) |
| Header | `X-CSRF-Token` |
| Form field | `csrf_token` (alternative to header) |
| Exempt | Bearer token requests |

On each request that mutates state, the server compares the `sentinel_csrf` cookie value against the value supplied in the header or form field. A mismatch returns 403.

---

## RBAC

Three built-in roles. Roles are assigned per user at creation or via Settings > Security.

| Role | Permissions |
|------|-------------|
| Admin | All |
| Operator | All except `users.manage` and `settings.modify` |
| Viewer | `containers.view`, `settings.view`, `logs.view`, `history.view` |

### Permission Reference

| Permission | Grants access to |
|------------|-----------------|
| `containers.view` | Read container list, detail, queue, stats, SSE stream |
| `containers.update` | Trigger scans, pull updates, switch registry source |
| `containers.approve` | Approve, reject, or ignore pending updates |
| `containers.rollback` | Roll back containers or services |
| `containers.manage` | Start, stop, restart, set per-container policy |
| `settings.view` | Read all settings, hooks, dependencies, cluster info |
| `settings.modify` | Write all settings, manage notifications/registries/cluster |
| `users.manage` | Create, delete, and configure user accounts |
| `logs.view` | Read activity logs |
| `history.view` | Read update history |

---

## Rate Limiting

Login attempts are throttled per username. Repeated failures result in:

- `ErrRateLimited` — temporary block, retry after a backoff period
- `ErrAccountLocked` — account locked until an admin intervenes

Rate limiting applies to the password login endpoint only. Passkey and Bearer token paths are not rate-limited at the same layer.

---

## TLS

| Mode | Configuration |
|------|---------------|
| External TLS (proxy) | No extra config needed; run Sentinel on HTTP behind a reverse proxy |
| Built-in TLS with own cert | Set `SENTINEL_TLS_CERT=/path/cert.pem` and `SENTINEL_TLS_KEY=/path/key.pem` |
| Built-in TLS with self-signed | Set `SENTINEL_TLS_AUTO=true`; Sentinel generates and stores a self-signed certificate on first start |

When using built-in TLS, set `SENTINEL_COOKIE_SECURE=true` so the session cookie is only sent over HTTPS.

---

## Cookie Reference

| Cookie | HttpOnly | SameSite | Secure | Purpose |
|--------|----------|----------|--------|---------|
| `sentinel_session` | Yes | Lax | Configurable (`SENTINEL_COOKIE_SECURE`) | Session authentication |
| `sentinel_csrf` | No | Lax | Configurable | CSRF double-submit value |
