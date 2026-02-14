# Authentication

Docker-Sentinel provides multiple authentication methods to secure access to the web dashboard and API. Authentication is optional but recommended for production deployments.

## Table of Contents

- [First-Time Setup](#first-time-setup)
- [Password Login](#password-login)
- [WebAuthn/Passkeys](#webauthnpasskeys)
- [Multi-User Support](#multi-user-support)
- [API Tokens](#api-tokens)
- [Session Management](#session-management)
- [TLS Configuration](#tls-configuration)
- [Disabling Authentication](#disabling-authentication)

## First-Time Setup

When you first access a fresh Docker-Sentinel installation, you'll be redirected to `/setup` to create the initial administrator account.

1. Navigate to `http://your-server:8080/setup` (or your configured port)
2. Enter a username (3-32 alphanumeric characters, underscores, and hyphens)
3. Enter a password (minimum 8 characters)
4. Click "Create Account"

Once the admin account is created, authentication is automatically enabled and you'll be redirected to the login page.

**Note:** The `/setup` endpoint is only accessible when no users exist in the system. After the first user is created, attempting to access `/setup` will redirect to the login page.

## Password Login

Docker-Sentinel uses industry-standard bcrypt password hashing to securely store credentials. Passwords are never stored in plaintext.

### Login Process

1. Navigate to the login page at `http://your-server:8080/login`
2. Enter your username and password
3. Click "Sign In"

Upon successful authentication, a session cookie is created and you'll be redirected to the dashboard.

### Rate Limiting

Login attempts are rate-limited to prevent brute-force attacks. After multiple failed attempts from the same IP address, further login attempts will be temporarily blocked. The rate limit applies per IP address, not per user account.

## WebAuthn/Passkeys

Docker-Sentinel supports WebAuthn for passwordless authentication using hardware security keys (YubiKey, Titan Security Key) or platform authenticators (Windows Hello, Touch ID, Face ID, Android biometrics).

### Environment Configuration

WebAuthn requires two environment variables to be set:

```bash
SENTINEL_WEBAUTHN_RPID=your-domain.com
SENTINEL_WEBAUTHN_ORIGINS=https://your-domain.com,https://alt-domain.com
```

- **SENTINEL_WEBAUTHN_RPID**: The Relying Party ID, typically your domain name (e.g., `example.com`). Must match the domain where Sentinel is accessed.
- **SENTINEL_WEBAUTHN_ORIGINS**: Comma-separated list of allowed origins (e.g., `https://example.com,https://sentinel.example.com`). Must include the full URL scheme.

**Important:** WebAuthn requires HTTPS. You must either:
- Set `SENTINEL_TLS_AUTO=true` for automatic self-signed certificates, or
- Provide custom TLS certificates via `SENTINEL_TLS_CERT` and `SENTINEL_TLS_KEY`, or
- Terminate TLS at a reverse proxy (ensure the origin matches your RPID)

### Registering a Passkey

1. Log in with your username and password
2. Navigate to **Account** (click your username in the top-right corner)
3. Scroll to the **Passkeys** section
4. Click **Register New Passkey**
5. Enter a friendly name for the device (e.g., "YubiKey 5", "iPhone Touch ID")
6. Follow your browser's prompt to activate your authenticator
7. The passkey will appear in your registered devices list

You can register multiple passkeys for redundancy.

### Signing in with a Passkey

1. On the login page, click **Sign in with passkey**
2. Follow your browser's prompt to authenticate with your registered device
3. You'll be logged in without entering a password

### Removing a Passkey

1. Navigate to **Account**
2. Find the passkey in the **Passkeys** section
3. Click the **Remove** button next to the device

## Multi-User Support

Administrators can create additional user accounts with granular role-based permissions.

### Creating a New User

1. Log in as an administrator
2. Navigate to **Settings** > **Security** tab
3. Scroll to the **Users** section
4. Click **Add User**
5. Enter username and password
6. Assign a role (Admin, Operator, or Viewer)
7. Click **Create**

### Roles and Permissions

Docker-Sentinel uses a role-based access control (RBAC) system with the following permissions:

| Permission | Description | Admin | Operator | Viewer |
|------------|-------------|-------|----------|--------|
| `containers.view` | View container status and details | ✓ | ✓ | ✓ |
| `containers.update` | Trigger update scans | ✓ | ✓ | |
| `containers.approve` | Approve/reject queued updates | ✓ | ✓ | |
| `containers.rollback` | Roll back containers to snapshots | ✓ | ✓ | |
| `containers.manage` | Manually update or pin containers | ✓ | ✓ | |
| `settings.view` | View application settings | ✓ | ✓ | ✓ |
| `settings.modify` | Modify settings and policies | ✓ | | |
| `users.manage` | Create, modify, and delete users | ✓ | | |
| `logs.view` | View application logs | ✓ | ✓ | ✓ |
| `history.view` | View update history | ✓ | ✓ | ✓ |

**Roles:**
- **Admin**: Full access to all features including user management and settings
- **Operator**: Can manage containers and approve updates but cannot modify settings or manage users
- **Viewer**: Read-only access to container status, logs, and history

Custom roles with fine-grained permissions can be created programmatically via the API.

### Managing Users

Administrators can modify existing users from **Settings** > **Security**:
- Change passwords
- Modify roles and permissions
- Enable/disable accounts
- Delete users

## API Tokens

API tokens provide long-lived authentication for programmatic access to Docker-Sentinel's REST API.

### Creating a Token

1. Log in to the web dashboard
2. Navigate to **Account**
3. Scroll to the **API Tokens** section
4. Click **Create New Token**
5. Enter a descriptive name (e.g., "CI Pipeline", "Monitoring Script")
6. Optionally set an expiration date
7. Click **Create**
8. **Copy the token immediately** — it will only be displayed once

### Using a Token

Include the token in the `Authorization` header as a Bearer token:

```bash
curl -H "Authorization: Bearer your-token-here" \
  https://your-server:8080/api/containers
```

### Token Security

- Tokens inherit the permissions of the user who created them
- Tokens are hashed in the database and cannot be retrieved after creation
- Store tokens securely (environment variables, secret managers, etc.)
- Rotate tokens regularly and revoke unused tokens

### Revoking a Token

1. Navigate to **Account**
2. Find the token in the **API Tokens** section
3. Click **Revoke** next to the token
4. Confirm the revocation

Revoked tokens are immediately invalidated and cannot be used for authentication.

## Session Management

Docker-Sentinel creates session cookies upon successful authentication. Sessions are managed server-side and can be controlled from the Account page.

### Session Expiry

The default session lifetime is **30 days**. Configure this with the `SENTINEL_SESSION_EXPIRY` environment variable:

```bash
SENTINEL_SESSION_EXPIRY=7d   # 7 days
SENTINEL_SESSION_EXPIRY=12h  # 12 hours
SENTINEL_SESSION_EXPIRY=30m  # 30 minutes
```

Supported units: `d` (days), `h` (hours), `m` (minutes), `s` (seconds).

### Viewing Active Sessions

1. Navigate to **Account**
2. Scroll to the **Active Sessions** section
3. You'll see a list of all active sessions including:
   - IP address
   - User agent (browser/device)
   - Login time
   - Last activity time

Your current session is highlighted.

### Revoking Sessions

**Revoke a single session:**
1. Find the session in the **Active Sessions** list
2. Click **Revoke** next to the session

**Revoke all sessions (except current):**
1. Click **Revoke All Other Sessions**
2. Confirm the action

This is useful if you suspect your account has been compromised or you've logged in from an untrusted device.

## TLS Configuration

Docker-Sentinel supports three TLS deployment models:

### 1. Automatic Self-Signed Certificates

Enable automatic TLS with a self-signed certificate:

```bash
SENTINEL_TLS_AUTO=true
```

This is suitable for development or internal networks where you can trust the self-signed certificate. Your browser will show a warning on first access.

### 2. Custom Certificates

Provide your own TLS certificate and private key:

```bash
SENTINEL_TLS_CERT=/path/to/cert.pem
SENTINEL_TLS_KEY=/path/to/key.pem
```

Use this with certificates from Let's Encrypt, your organisation's PKI, or a commercial CA.

### 3. Reverse Proxy Termination

Run Docker-Sentinel without TLS and terminate HTTPS at a reverse proxy (Nginx, Caddy, Traefik, Cloudflare Tunnel):

```nginx
# Nginx example
server {
    listen 443 ssl;
    server_name sentinel.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Note:** If using WebAuthn with a reverse proxy, ensure `SENTINEL_WEBAUTHN_ORIGINS` includes the HTTPS URL that users access (e.g., `https://sentinel.example.com`), not the internal HTTP URL.

## Disabling Authentication

For testing environments or deployments behind external authentication (VPN, SSO gateway), you can disable Docker-Sentinel's built-in authentication:

```bash
SENTINEL_AUTH_ENABLED=false
```

**Warning:** This makes the dashboard and API publicly accessible without any authentication. Only use this in trusted network environments or when protected by external authentication layers.

### Auto-Enabling Authentication

By default, authentication is automatically enabled when the first user is created via `/setup`. If no users exist in the database, authentication is disabled and the `/setup` page is accessible.

This auto-enable behaviour can be overridden with `SENTINEL_AUTH_ENABLED=false`, but this is **not recommended** for production deployments.

---

## Environment Variables Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_AUTH_ENABLED` | `true` (when users exist) | Enable/disable authentication |
| `SENTINEL_SESSION_EXPIRY` | `30d` | Session lifetime (e.g., `7d`, `12h`, `30m`) |
| `SENTINEL_WEBAUTHN_RPID` | *(none)* | WebAuthn Relying Party ID (domain) |
| `SENTINEL_WEBAUTHN_ORIGINS` | *(none)* | Comma-separated allowed origins for WebAuthn |
| `SENTINEL_TLS_AUTO` | `false` | Enable automatic self-signed TLS certificates |
| `SENTINEL_TLS_CERT` | *(none)* | Path to custom TLS certificate |
| `SENTINEL_TLS_KEY` | *(none)* | Path to custom TLS private key |

---

## Security Best Practices

1. **Use strong passwords** — minimum 12 characters with a mix of character types
2. **Enable WebAuthn** — hardware keys provide phishing-resistant authentication
3. **Always use TLS** — especially if accessing Sentinel over untrusted networks
4. **Rotate API tokens** — set expiration dates and rotate tokens regularly
5. **Review sessions** — periodically check active sessions and revoke unknown devices
6. **Principle of least privilege** — assign users the minimum role needed for their tasks
7. **Keep Docker-Sentinel updated** — security patches are included in releases

---

For API authentication examples and programmatic user management, see the [API Reference](API-Reference.md).
