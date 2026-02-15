# Authentication

Docker-Sentinel provides multi-user authentication with password login, WebAuthn/passkey support, role-based access control, and API tokens.

## First-Time Setup

When you first access a fresh Docker-Sentinel installation, you will be redirected to `/setup` to create the initial administrator account.

1. Navigate to `http://your-server:8080`
2. Enter a username (3-32 alphanumeric characters, underscores, and hyphens)
3. Enter a password (minimum 12 characters)
4. Click **Create Account**

Once the admin account is created, authentication is automatically enabled and you will be redirected to the login page.

The `/setup` endpoint is only accessible when no users exist in the system. After the first user is created, attempting to access `/setup` redirects to the login page.

![Login Page](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/login.png)

## Password Authentication

Sentinel uses bcrypt to hash passwords. Passwords are never stored in plaintext.

1. Navigate to the login page at `/login`
2. Enter your username and password
3. Click **Sign In**

A session cookie is created on successful authentication.

## WebAuthn / Passkey Login

Docker-Sentinel supports WebAuthn for passwordless authentication using hardware security keys (YubiKey, Titan Security Key) or platform authenticators (Windows Hello, Touch ID, Face ID, Android biometrics).

### Prerequisites

WebAuthn requires two environment variables:

```bash
-e SENTINEL_WEBAUTHN_RPID=sentinel.example.com \
-e SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com
```

- **`SENTINEL_WEBAUTHN_RPID`** -- the Relying Party ID, typically your domain name. Must match the domain where users access Sentinel.
- **`SENTINEL_WEBAUTHN_ORIGINS`** -- comma-separated list of allowed origins. Must include the full URL scheme (e.g. `https://sentinel.example.com`).

WebAuthn requires HTTPS. You must either:
- Set `SENTINEL_TLS_AUTO=true` for automatic self-signed certificates, or
- Provide custom TLS certificates via `SENTINEL_TLS_CERT` and `SENTINEL_TLS_KEY`, or
- Terminate TLS at a reverse proxy (ensure the origin matches your RPID)

### Registering a Passkey

1. Log in with your username and password
2. Navigate to **Account** (click your username in the top-right corner)
3. Scroll to the **Passkeys** section
4. Click **Register New Passkey**
5. Enter a friendly name for the device (e.g. "YubiKey 5", "iPhone Touch ID")
6. Follow your browser's prompt to activate your authenticator
7. The passkey appears in your registered devices list

You can register multiple passkeys for redundancy.

### Signing In with a Passkey

1. On the login page, click **Sign in with passkey**
2. Follow your browser's prompt to authenticate with your registered device
3. You are logged in without entering a password

### Removing a Passkey

1. Navigate to **Account**
2. Find the passkey in the **Passkeys** section
3. Click **Remove** next to the device

## Multi-User Support

Administrators can create additional user accounts with role-based access control.

### Roles and Permissions

| Permission | Description | Admin | Operator | Viewer |
|------------|-------------|:-----:|:--------:|:------:|
| `containers.view` | View container status and details | Yes | Yes | Yes |
| `containers.update` | Trigger update scans | Yes | Yes | |
| `containers.approve` | Approve/reject queued updates | Yes | Yes | |
| `containers.rollback` | Roll back containers to snapshots | Yes | Yes | |
| `containers.manage` | Start/stop/restart containers, change policies | Yes | Yes | |
| `settings.view` | View application settings | Yes | Yes | Yes |
| `settings.modify` | Modify settings and policies | Yes | | |
| `users.manage` | Create, modify, and delete users | Yes | | |
| `logs.view` | View application logs | Yes | Yes | Yes |
| `history.view` | View update history | Yes | Yes | Yes |

**Summary:**
- **Admin** -- full access to all features including user management and settings
- **Operator** -- can manage containers and approve updates but cannot modify settings or manage users
- **Viewer** -- read-only access to container status, logs, and history

### Creating a New User

1. Log in as an administrator
2. Navigate to **Settings > Security**
3. Scroll to the **Users** section
4. Click **Add User**
5. Enter username and password
6. Assign a role (Admin, Operator, or Viewer)
7. Click **Create**

### Managing Users

From **Settings > Security**, administrators can:

- Change user passwords
- Modify roles
- Delete users

![Settings - Security](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/settings-auth.png)

## API Tokens

API tokens provide long-lived authentication for programmatic access to the [REST API](REST-API).

### Creating a Token

1. Log in to the web dashboard
2. Navigate to **Account**
3. Scroll to the **API Tokens** section
4. Click **Create New Token**
5. Enter a descriptive name (e.g. "CI Pipeline", "Monitoring Script")
6. Click **Create**
7. **Copy the token immediately** -- it is only displayed once

### Using a Token

Include the token in the `Authorization` header:

```bash
curl -H "Authorization: Bearer your-token-here" \
  https://sentinel.example.com/api/containers
```

### Token Security

- Tokens inherit the permissions of the user who created them
- Tokens are hashed in the database and cannot be retrieved after creation
- Store tokens securely (environment variables, secret managers, etc.)
- Rotate tokens regularly and revoke unused tokens

### Revoking a Token

1. Navigate to **Account**
2. Find the token in the **API Tokens** section
3. Click **Revoke**

Revoked tokens are immediately invalidated.

## Session Management

### Session Expiry

The default session lifetime is **30 days** (`720h`). Configure with:

```bash
-e SENTINEL_SESSION_EXPIRY=720h   # 30 days (default)
-e SENTINEL_SESSION_EXPIRY=168h   # 7 days
-e SENTINEL_SESSION_EXPIRY=12h    # 12 hours
```

### Viewing Active Sessions

1. Navigate to **Account**
2. Scroll to the **Active Sessions** section
3. View all active sessions with IP address, user agent, login time, and last activity

Your current session is highlighted.

### Revoking Sessions

- **Single session:** click **Revoke** next to the session
- **All other sessions:** click **Revoke All Other Sessions**

This is useful if you suspect your account has been compromised or you have logged in from an untrusted device.

## TLS / HTTPS

Docker-Sentinel supports three TLS deployment models:

### 1. Automatic Self-Signed Certificate

```bash
-e SENTINEL_TLS_AUTO=true
```

Suitable for development or internal networks. Your browser will show a certificate warning on first access.

### 2. Custom Certificates

```bash
-v /path/to/cert.pem:/certs/cert.pem \
-v /path/to/key.pem:/certs/key.pem \
-e SENTINEL_TLS_CERT=/certs/cert.pem \
-e SENTINEL_TLS_KEY=/certs/key.pem
```

Use with certificates from Let's Encrypt, your organisation's PKI, or a commercial CA.

### 3. Reverse Proxy Termination

Run Sentinel without TLS and terminate HTTPS at a reverse proxy (Nginx, Caddy, Traefik, Cloudflare Tunnel):

```nginx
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

If using WebAuthn with a reverse proxy, ensure `SENTINEL_WEBAUTHN_ORIGINS` includes the HTTPS URL that users access (e.g. `https://sentinel.example.com`), not the internal HTTP URL.

## Rate Limiting

Login attempts are rate-limited to prevent brute-force attacks:

- Multiple failed attempts from the same IP trigger a temporary lock
- Successful login resets the failure counter
- Rate limiting applies per IP address, not per user account

## Disabling Authentication

For testing environments or deployments behind external authentication (VPN, SSO gateway):

```bash
-e SENTINEL_AUTH_ENABLED=false
```

**Warning:** this makes the dashboard and API publicly accessible without any authentication. Only use in trusted network environments.

## Security Best Practices

1. **Use strong passwords** -- minimum 12 characters with a mix of character types
2. **Enable WebAuthn** -- hardware keys provide phishing-resistant authentication
3. **Always use TLS** -- especially if accessing Sentinel over untrusted networks
4. **Rotate API tokens** -- set expiration dates and rotate tokens regularly
5. **Review sessions** -- periodically check active sessions and revoke unknown devices
6. **Principle of least privilege** -- assign users the minimum role needed for their tasks

## See Also

- [Configuration](Configuration) -- all authentication environment variables
- [REST API](REST-API) -- authentication endpoints and examples
- [Troubleshooting](Troubleshooting) -- WebAuthn and login issues
