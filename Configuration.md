# Configuration

Docker-Sentinel is configured via environment variables. Many settings can be changed at runtime through the web UI Settings page without requiring a container restart.

## Configuration Methods

**Environment Variables (initial configuration):**
- Set when creating the container (`docker run -e VARIABLE=value`)
- Persisted in container configuration
- Applied on container start

**Runtime Settings (dynamic configuration):**
- Changed via web UI Settings page
- Stored in BoltDB (`/data/sentinel.db`)
- Take effect immediately without restart
- Override environment variable defaults

## Core Settings

| Variable | Default | Runtime Changeable | Description |
|----------|---------|-------------------|-------------|
| `SENTINEL_POLL_INTERVAL` | `6h` | Yes | How often to scan for updates. Accepts Go duration format (`1h`, `30m`, `12h`) |
| `SENTINEL_GRACE_PERIOD` | `30s` | Yes | Wait time after container update before running health check |
| `SENTINEL_DEFAULT_POLICY` | `manual` | Yes | Default update policy for containers without `sentinel.policy` label. Options: `auto`, `manual`, `pinned` |
| `SENTINEL_LATEST_AUTO_UPDATE` | `true` | Yes | Automatically update containers using `:latest` tag when digest changes |
| `SENTINEL_DB_PATH` | `/data/sentinel.db` | No | BoltDB database file path. Mount a volume to persist data |
| `SENTINEL_LOG_JSON` | `true` | No | Enable JSON structured logging. Set to `false` for human-readable logs |
| `SENTINEL_DOCKER_SOCK` | `/var/run/docker.sock` | No | Docker socket path. Usually bind-mounted from host |

## Web Dashboard

| Variable | Default | Runtime Changeable | Description |
|----------|---------|-------------------|-------------|
| `SENTINEL_WEB_ENABLED` | `true` | No | Enable web dashboard and API |
| `SENTINEL_WEB_PORT` | `8080` | No | Web dashboard listening port |
| `SENTINEL_TLS_CERT` | | No | Path to TLS certificate file (PEM format) |
| `SENTINEL_TLS_KEY` | | No | Path to TLS private key file (PEM format) |
| `SENTINEL_TLS_AUTO` | `false` | No | Generate self-signed TLS certificate on startup |

**TLS Configuration:**

To enable HTTPS:

```bash
# Using your own certificate
-v /path/to/cert.pem:/certs/cert.pem \
-v /path/to/key.pem:/certs/key.pem \
-e SENTINEL_TLS_CERT=/certs/cert.pem \
-e SENTINEL_TLS_KEY=/certs/key.pem
```

```bash
# Using auto-generated self-signed certificate
-e SENTINEL_TLS_AUTO=true
```

## Authentication

| Variable | Default | Runtime Changeable | Description |
|----------|---------|-------------------|-------------|
| `SENTINEL_AUTH_ENABLED` | (auto-detect) | No | Force authentication on (`true`) or off (`false`). Omit to auto-detect based on network exposure |
| `SENTINEL_SESSION_EXPIRY` | `720h` | No | Session lifetime (default 30 days). Accepts Go duration format |
| `SENTINEL_COOKIE_SECURE` | `true` | No | Set Secure flag on session cookies (requires HTTPS) |
| `SENTINEL_WEBAUTHN_RPID` | | No | WebAuthn Relying Party ID (your domain, e.g., `sentinel.example.com`) |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | `Docker-Sentinel` | No | WebAuthn display name shown during passkey registration |
| `SENTINEL_WEBAUTHN_ORIGINS` | | No | Comma-separated list of allowed WebAuthn origins (e.g., `https://sentinel.example.com,https://192.168.1.57:8080`) |

**Authentication Behaviour:**

- If `SENTINEL_AUTH_ENABLED` is not set, Sentinel auto-detects network exposure:
  - Binds to `127.0.0.1` or `localhost`: authentication disabled
  - Binds to `0.0.0.0` or public interface: authentication enabled
- First user to register becomes the admin
- Passkey authentication via WebAuthn (FIDO2)
- Session tokens stored in secure cookies

**WebAuthn Setup:**

```bash
-e SENTINEL_WEBAUTHN_RPID=sentinel.example.com \
-e SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com
```

For local development:
```bash
-e SENTINEL_AUTH_ENABLED=true \
-e SENTINEL_WEBAUTHN_RPID=localhost \
-e SENTINEL_WEBAUTHN_ORIGINS=http://localhost:8080
```

## Notifications

Notifications can be configured via environment variables (legacy) or through the web UI Settings page (recommended).

### Gotify

| Variable | Default | Runtime Changeable | Description |
|----------|---------|-------------------|-------------|
| `SENTINEL_GOTIFY_URL` | | Yes | Gotify server URL (e.g., `http://gotify.example.com`) |
| `SENTINEL_GOTIFY_TOKEN` | | Yes | Gotify application token |

**Environment variable example:**
```bash
-e SENTINEL_GOTIFY_URL=http://192.168.1.57:62334 \
-e SENTINEL_GOTIFY_TOKEN=your-app-token
```

**Web UI configuration:**
Navigate to Settings → Notifications → Gotify and enter URL and token.

### Webhook

| Variable | Default | Runtime Changeable | Description |
|----------|---------|-------------------|-------------|
| `SENTINEL_WEBHOOK_URL` | | Yes | Webhook endpoint URL |
| `SENTINEL_WEBHOOK_HEADERS` | | Yes | Custom HTTP headers in `Key:Value` format, comma-separated |

**Environment variable example:**
```bash
-e SENTINEL_WEBHOOK_URL=https://webhook.example.com/sentinel \
-e SENTINEL_WEBHOOK_HEADERS="Authorization:Bearer token123,X-Custom-Header:value"
```

**Webhook payload format:**
```json
{
  "event": "update_queued",
  "container": "nginx",
  "timestamp": "2026-02-14T10:30:00Z",
  "details": {
    "current_image": "nginx:1.25.3",
    "latest_image": "nginx:1.25.4",
    "policy": "manual"
  }
}
```

### Notification Events

The following events trigger notifications:

- `update_queued`: New update added to approval queue
- `update_approved`: Update approved and applied
- `update_failed`: Container update failed
- `health_check_failed`: Post-update health check failed
- `rollback`: Container rolled back to previous version
- `scan_error`: Error during update scan

## Runtime Settings

The following settings can be changed from the web UI Settings page and take effect immediately:

**Scanning Settings:**
- Poll interval
- Grace period
- Default policy
- Latest tag auto-update behaviour

**Notification Settings:**
- Gotify URL and token
- Webhook URL and headers
- Notification events to enable/disable

**Changes made via the web UI are persisted to the database and survive container restarts.**

## Container Labels

Individual container behaviour is controlled via Docker labels:

| Label | Values | Description |
|-------|--------|-------------|
| `sentinel.policy` | `auto`, `manual`, `pinned` | Update policy for this container |
| `sentinel.self` | `true` | Skip self-update (for Sentinel's own container) |

**Label examples:**
```bash
# Auto-update container
docker run -l sentinel.policy=auto nginx:latest

# Require manual approval
docker run -l sentinel.policy=manual postgres:16

# Pin to current version (never update)
docker run -l sentinel.policy=pinned redis:7.2.4

# Prevent Sentinel from updating itself
docker run -l sentinel.self=true \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/will-luck/docker-sentinel:latest
```

## Complete Example

Docker run command with full configuration:

```bash
docker run -d \
  --name sentinel \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  -e SENTINEL_GRACE_PERIOD=30s \
  -e SENTINEL_DEFAULT_POLICY=manual \
  -e SENTINEL_LATEST_AUTO_UPDATE=true \
  -e SENTINEL_WEB_PORT=8080 \
  -e SENTINEL_TLS_AUTO=true \
  -e SENTINEL_WEBAUTHN_RPID=sentinel.example.com \
  -e SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com \
  -e SENTINEL_GOTIFY_URL=http://gotify.example.com \
  -e SENTINEL_GOTIFY_TOKEN=your-app-token \
  -l sentinel.self=true \
  ghcr.io/will-luck/docker-sentinel:latest
```

## Configuration Precedence

1. Runtime settings (from web UI) - highest priority
2. Environment variables
3. Built-in defaults - lowest priority

**Example:** If you set `SENTINEL_POLL_INTERVAL=12h` as an environment variable but then change it to `6h` in the web UI, the `6h` value will be used and persisted across restarts.
