# Configuration Reference

All configuration is via environment variables. Settings marked with `*` can also be changed at runtime from the web UI without a container restart. Runtime changes are persisted to the database and survive restarts.

## Core

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_POLL_INTERVAL` | `6h` | How often to scan for updates. Go duration format (`1h`, `30m`). `*` |
| `SENTINEL_GRACE_PERIOD` | `30s` | Wait time after update before health check. `*` |
| `SENTINEL_DEFAULT_POLICY` | `manual` | Policy for unlabelled containers. `auto`, `manual`, or `pinned`. `*` |
| `SENTINEL_LATEST_AUTO_UPDATE` | `true` | Auto-update `:latest`-tagged containers when digest changes. `*` |
| `SENTINEL_DB_PATH` | `/data/sentinel.db` | BoltDB database path. |
| `SENTINEL_LOG_JSON` | `true` | JSON structured logging. Set `false` for human-readable output. |
| `SENTINEL_DOCKER_SOCK` | `/var/run/docker.sock` | Docker socket path. |
| `SENTINEL_IMAGE_CLEANUP` | `true` | Remove old images after successful updates. `*` |
| `SENTINEL_SCHEDULE` | _(empty)_ | Cron expression for scan scheduling (e.g. `0 2 * * *`). Runs alongside `POLL_INTERVAL`. `*` |
| `SENTINEL_HOOKS` | `false` | Enable lifecycle hooks. `*` |
| `SENTINEL_HOOKS_WRITE_LABELS` | `false` | Write hook config back to container labels for portability. `*` |
| `SENTINEL_DEPS` | `true` | Enable dependency-aware update ordering. `*` |
| `SENTINEL_ROLLBACK_POLICY` | _(empty)_ | Policy to apply to a container after rollback (e.g. `pinned`). |
| `SENTINEL_METRICS` | `false` | Enable Prometheus metrics at `/metrics`. `*` |

## Web & Auth

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_WEB_ENABLED` | `true` | Enable web dashboard and API. |
| `SENTINEL_WEB_PORT` | `8080` | Web dashboard listen port. |
| `SENTINEL_AUTH_ENABLED` | _(auto)_ | Force auth on (`true`) or off (`false`). Omit to auto-detect: enabled when users exist. |
| `SENTINEL_SESSION_EXPIRY` | `720h` | Session lifetime (30 days). Go duration format. |
| `SENTINEL_COOKIE_SECURE` | `true` | Set `Secure` flag on session cookies. Disable for HTTP-only setups. |
| `SENTINEL_TLS_CERT` | _(empty)_ | TLS certificate file path (PEM). Must be set with `SENTINEL_TLS_KEY`. |
| `SENTINEL_TLS_KEY` | _(empty)_ | TLS private key file path (PEM). Must be set with `SENTINEL_TLS_CERT`. |
| `SENTINEL_TLS_AUTO` | `false` | Auto-generate a self-signed TLS certificate on startup. |
| `SENTINEL_WEBAUTHN_RPID` | _(empty)_ | WebAuthn Relying Party ID (e.g. `sentinel.example.com`). Requires `SENTINEL_WEBAUTHN_ORIGINS`. |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | `Docker-Sentinel` | WebAuthn display name shown by authenticators. |
| `SENTINEL_WEBAUTHN_ORIGINS` | _(empty)_ | Allowed WebAuthn origins, comma-separated (e.g. `https://sentinel.example.com`). |

## Cluster

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_MODE` | _(empty)_ | Instance role: `server` or `agent`. Omit for standalone. |
| `SENTINEL_CLUSTER` | `false` | Enable cluster mode on a server instance (starts gRPC listener). |
| `SENTINEL_CLUSTER_PORT` | `9443` | gRPC listen port (server) or connect port (agent). |
| `SENTINEL_CLUSTER_DIR` | `/data/cluster` | Directory for mTLS certificates and cluster state. |
| `SENTINEL_SERVER_ADDR` | _(empty)_ | Server gRPC address for agents (`host:port`). Required in agent mode. |
| `SENTINEL_ENROLL_TOKEN` | _(empty)_ | One-time enrollment token for agent registration. |
| `SENTINEL_HOST_NAME` | _(empty)_ | Display name for this host in the cluster view. |
| `SENTINEL_GRACE_PERIOD_OFFLINE` | `30m` | Time before an agent enters autonomous mode when server is unreachable. |

## Legacy Notifications

These environment variables are still supported. The web UI notification settings are recommended for new setups.

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_GOTIFY_URL` | _(empty)_ | Gotify server URL. |
| `SENTINEL_GOTIFY_TOKEN` | _(empty)_ | Gotify application token. |
| `SENTINEL_WEBHOOK_URL` | _(empty)_ | Webhook URL for JSON POST notifications. |
| `SENTINEL_WEBHOOK_HEADERS` | _(empty)_ | Custom webhook headers, comma-separated `Key:Value` pairs. |
