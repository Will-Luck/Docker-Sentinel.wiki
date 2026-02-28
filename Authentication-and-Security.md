# Authentication and Security

![Login](images/01-login.png)

---

## First-Run Setup

On first start, Sentinel opens a 5-minute setup window during which `/setup` is accessible without authentication. Once the wizard completes (or the window expires) the endpoint is permanently disabled.

---

## Password Authentication

| Property | Detail |
|----------|--------|
| Hashing | bcrypt |
| Minimum length | 8 characters |
| Complexity | Must contain at least one letter and one digit |
| Username | Case-sensitive |
| Rate limit | 5 failed attempts per IP in 5 minutes |
| Account lockout | After 10 failures — locked for 30 minutes |

Passwords are never stored in plaintext.

Login routes:

| Method  | Path     | Purpose            |
|---------|----------|--------------------|
| `GET`   | `/login` | Render login page  |
| `POST`  | `/login` | Submit credentials |

---

## WebAuthn / Passkeys

FIDO2 passwordless authentication via hardware keys, biometrics, or platform authenticators. Opt-in — requires environment variables before use.

| Variable | Purpose | Example |
|----------|---------|---------|
| `SENTINEL_WEBAUTHN_RPID` | Relying Party ID — must match the host serving the UI | `sentinel.example.com` |
| `SENTINEL_WEBAUTHN_ORIGINS` | Comma-separated allowed origins | `https://sentinel.example.com` |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | Human-readable site name shown in authenticator prompts | `Docker Sentinel` |

When at least one passkey is registered, a **Use passkey** option appears on the login page. Multiple passkeys can be registered per account. Manage them under Settings > Security.

The availability endpoint (`GET /api/auth/passkeys/available`) is public and returns `{"available": true}` when passkeys are configured server-side.

![Auth Settings](images/settings-auth.png)

---

## OIDC / Single Sign-On

Login via OpenID Connect providers such as Authelia, Authentik, Keycloak, and others.

| Variable | Purpose | Example |
|----------|---------|---------|
| `SENTINEL_OIDC_PROVIDER` | Provider URL (issuer) | `https://auth.example.com` |
| `SENTINEL_OIDC_CLIENT_ID` | OAuth2 client ID | `sentinel` |
| `SENTINEL_OIDC_CLIENT_SECRET` | OAuth2 client secret | _(from provider)_ |
| `SENTINEL_OIDC_REDIRECT_URL` | Redirect URI after login | `https://sentinel.example.com/api/auth/oidc/callback` |
| `SENTINEL_OIDC_AUTO_CREATE` | Auto-create user accounts on first login | `true` |
| `SENTINEL_OIDC_DEFAULT_ROLE` | Role assigned to auto-created users | `viewer` |

When configured, a **Sign in with SSO** button appears on the login page. Users authenticated via OIDC receive a standard Sentinel session.

![Security Settings](images/10-settings-security.png)

---

## TOTP / Two-Factor Authentication

Time-based one-time passwords as a second authentication factor.

| Property | Detail |
|----------|--------|
| Algorithm | SHA-1 (RFC 6238 standard) |
| Period | 30 seconds |
| Digits | 6 |
| Recovery codes | 8 single-use codes generated at enrolment |

### Enabling 2FA

1. Go to **My Account > Two-Factor Authentication**.
2. Click **Enable 2FA**.
3. Scan the QR code with an authenticator app (Google Authenticator, Authy, etc.).
4. Enter the 6-digit code to confirm.
5. Save the recovery codes in a secure location.

After enabling, login requires both password and TOTP code. Recovery codes can be used if the authenticator is unavailable.

---

## Sessions

| Property | Detail |
|----------|--------|
| Token format | 64-character lowercase hex (32 random bytes) |
| Generation | `crypto/rand` |
| Storage | BoltDB |
| Default expiry | 720 hours (30 days) |
| Expiry override | `SENTINEL_SESSION_EXPIRY` (e.g. `168h`) |
| Cookie name | `sentinel_session` |
| Cookie flags | HttpOnly, SameSite=Lax |
| Secure flag | Set when `SENTINEL_COOKIE_SECURE=true` |

Sessions are listed and revocable individually or in bulk from the Account page or via the API.

---

## API Tokens

Long-lived tokens for automation and scripting.

| Property | Detail |
|----------|--------|
| Format | `stk_` prefix + base64url-encoded random bytes |
| Storage | SHA-256 hash only; plaintext shown once at creation |
| Transport | `Authorization: Bearer stk_...` header |
| CSRF | Exempt |
| Scope | Supports expiry and permission scoping |

Tokens with no expiry remain valid until deleted. Remove unused tokens from Settings > Security.

---

## CSRF Protection

Sentinel uses the double-submit cookie pattern.

| Component | Detail |
|-----------|--------|
| Cookie name | `sentinel_csrf` |
| Cookie flags | Not HttpOnly — JavaScript must read it |
| Header | `X-CSRF-Token` |
| Form field | `csrf_token` (alternative to header) |
| Applies to | POST, PUT, DELETE, PATCH requests with session cookies |
| Exempt | Bearer token requests |

On each mutating request the server compares the `sentinel_csrf` cookie value against the header or form field. A mismatch returns 403.

---

## RBAC

Three built-in roles with ten permissions. Roles are assigned per user at creation or via Settings > Users.

| Role | Permissions |
|------|-------------|
| Admin | `containers.view`, `containers.update`, `containers.approve`, `containers.rollback`, `containers.manage`, `settings.view`, `settings.modify`, `users.manage`, `logs.view`, `history.view` |
| Operator | `containers.view`, `containers.update`, `containers.approve`, `containers.rollback`, `containers.manage`, `settings.view`, `logs.view`, `history.view` |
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

## TLS

| Mode | Configuration |
|------|---------------|
| Reverse proxy (recommended) | Run Sentinel on HTTP behind a proxy; no extra config needed |
| Bring your own certificate | `SENTINEL_TLS_CERT=/path/cert.pem` and `SENTINEL_TLS_KEY=/path/key.pem` |
| Auto self-signed | `SENTINEL_TLS_AUTO=true` — Sentinel generates and stores a cert on first start |

When using built-in TLS, also set `SENTINEL_COOKIE_SECURE=true`.

### Reverse Proxy Examples

**nginx** — with WebSocket and SSE support:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;           # required for SSE
    proxy_cache off;
    proxy_read_timeout 86400s;     # keep SSE connection open
}
```

**Caddy:**

```caddy
sentinel.example.com {
    reverse_proxy localhost:8080
}
```

Caddy handles TLS automatically via Let's Encrypt. No additional Sentinel config is required.

---

## Cookie Reference

| Cookie | HttpOnly | SameSite | Secure | Purpose |
|--------|----------|----------|--------|---------|
| `sentinel_session` | Yes | Lax | Configurable (`SENTINEL_COOKIE_SECURE`) | Session authentication |
| `sentinel_csrf` | No | Lax | Configurable | CSRF double-submit value |
