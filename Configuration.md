# Configuration

Docker-Sentinel is configured via environment variables. Settings marked with **\*** can also be changed at runtime from the web UI without requiring a container restart.

## Configuration Precedence

1. **Runtime settings** (from web UI) -- highest priority
2. **Environment variables**
3. **Built-in defaults** -- lowest priority

Runtime changes are persisted to the database and survive container restarts.

## Core

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_POLL_INTERVAL` | `6h` | How often to scan for updates. Accepts Go duration format (`1h`, `30m`, `12h`). **\*** |
| `SENTINEL_GRACE_PERIOD` | `30s` | Wait time after container update before running health check. **\*** |
| `SENTINEL_DEFAULT_POLICY` | `manual` | Default [update policy](Update-Policies) for containers without a `sentinel.policy` label. Options: `auto`, `manual`, `pinned`. **\*** |
| `SENTINEL_LATEST_AUTO_UPDATE` | `true` | Auto-update `:latest`-tagged containers when a new digest is detected, regardless of their policy. **\*** |
| `SENTINEL_DB_PATH` | `/data/sentinel.db` | BoltDB database file path. Mount a volume to persist data. |
| `SENTINEL_LOG_JSON` | `true` | Enable JSON structured logging. Set to `false` for human-readable logs. |
| `SENTINEL_DOCKER_SOCK` | `/var/run/docker.sock` | Docker socket path. Usually bind-mounted from host. |
| `SENTINEL_IMAGE_CLEANUP` | `true` | Automatically remove old images after successful updates. **\*** |
| `SENTINEL_SCHEDULE` | _(empty)_ | Cron expression for scan scheduling (e.g. `0 2 * * *` for 2:00 AM daily). When set, runs alongside `POLL_INTERVAL`. **\*** |
| `SENTINEL_METRICS` | `false` | Enable Prometheus metrics at `/metrics`. **\*** |
| `SENTINEL_HOOKS` | `false` | Enable [lifecycle hooks](Advanced-Features#lifecycle-hooks). **\*** |
| `SENTINEL_HOOKS_WRITE_LABELS` | `false` | Persist hook configuration as container labels for portability. **\*** |
| `SENTINEL_DEPS` | `true` | Enable [dependency-aware updates](Advanced-Features#dependency-aware-updates). **\*** |

## Web & Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_WEB_ENABLED` | `true` | Enable web dashboard and API. |
| `SENTINEL_WEB_PORT` | `8080` | Web dashboard listening port inside the container. |
| `SENTINEL_AUTH_ENABLED` | _(auto)_ | Force auth on (`true`) or off (`false`). Omit to auto-detect: enabled when users exist in the database. |
| `SENTINEL_SESSION_EXPIRY` | `720h` | Session lifetime (30 days default). Accepts Go duration format. |
| `SENTINEL_COOKIE_SECURE` | `true` | Set `Secure` flag on session cookies. Disable for HTTP-only setups. |
| `SENTINEL_TLS_CERT` | _(empty)_ | Path to TLS certificate file (PEM format). |
| `SENTINEL_TLS_KEY` | _(empty)_ | Path to TLS private key file (PEM format). Both `CERT` and `KEY` must be set together. |
| `SENTINEL_TLS_AUTO` | `false` | Generate self-signed TLS certificate on startup. |
| `SENTINEL_WEBAUTHN_RPID` | _(empty)_ | WebAuthn Relying Party ID (your domain, e.g. `sentinel.example.com`). |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | `Docker-Sentinel` | WebAuthn display name shown during passkey registration. |
| `SENTINEL_WEBAUTHN_ORIGINS` | _(empty)_ | Comma-separated allowed WebAuthn origins (e.g. `https://sentinel.example.com`). |

## Legacy Notifications

These environment variables are still supported but the web UI is recommended for new setups. See [Notifications](Notifications) for the full provider list.

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_GOTIFY_URL` | _(empty)_ | Gotify server URL (e.g. `http://gotify.example.com`). |
| `SENTINEL_GOTIFY_TOKEN` | _(empty)_ | Gotify application token. |
| `SENTINEL_WEBHOOK_URL` | _(empty)_ | Webhook URL for JSON POST notifications. |
| `SENTINEL_WEBHOOK_HEADERS` | _(empty)_ | Custom webhook headers, comma-separated `Key:Value` pairs. |

## Docker Compose Example

```yaml
services:
  docker-sentinel:
    image: willluck/docker-sentinel:latest
    container_name: docker-sentinel
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - sentinel-data:/data
    ports:
      - "8080:8080"
    environment:
      # Core
      - SENTINEL_POLL_INTERVAL=6h
      - SENTINEL_GRACE_PERIOD=30s
      - SENTINEL_DEFAULT_POLICY=manual
      - SENTINEL_LATEST_AUTO_UPDATE=true
      - SENTINEL_IMAGE_CLEANUP=true
      # Scheduling
      - SENTINEL_SCHEDULE=0 2 * * *
      # Advanced
      - SENTINEL_DEPS=true
      - SENTINEL_HOOKS=false
      - SENTINEL_METRICS=false
      # Authentication
      - SENTINEL_TLS_AUTO=true
      - SENTINEL_WEBAUTHN_RPID=sentinel.example.com
      - SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com
    labels:
      - sentinel.policy=manual

volumes:
  sentinel-data:
```

![Settings - General](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/settings-general.png)

## Runtime Settings

The following settings can be changed from the **Settings** page in the web UI and take effect immediately without a container restart:

- Poll interval
- Grace period
- Default policy
- `:latest` auto-update behaviour
- Image cleanup toggle
- Cron schedule
- Hooks enabled/disabled
- Hooks write labels
- Dependency-aware updates
- Metrics enabled/disabled
- Pause/resume scanning
- Container name filters

All runtime changes are persisted to the BoltDB database. If a runtime setting and an environment variable conflict, the runtime setting takes priority.

## See Also

- [Getting Started](Getting-Started) -- installation and first run
- [Container Labels](Container-Labels) -- per-container configuration via Docker labels
- [Notifications](Notifications) -- notification provider setup
- [Authentication](Authentication) -- users, passkeys, and TLS
- [Advanced Features](Advanced-Features) -- hooks, metrics, cron, dependencies
