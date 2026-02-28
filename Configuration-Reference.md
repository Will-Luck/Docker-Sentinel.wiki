# Configuration Reference

All configuration is via environment variables. Settings marked `*` can also be changed at runtime from the web UI without a container restart; changes are persisted to the database and survive restarts.

---

## Core

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_DOCKER_SOCK` | `/var/run/docker.sock` | Docker socket path |
| `SENTINEL_POLL_INTERVAL` | `6h` | Scan interval (e.g. `1h`, `30m`). `*` |
| `SENTINEL_GRACE_PERIOD` | `30s` | Wait after update before health check. `*` |
| `SENTINEL_DEFAULT_POLICY` | `manual` | Policy for unlabelled containers: `auto`, `manual`, or `pinned`. `*` |
| `SENTINEL_LATEST_AUTO_UPDATE` | `true` | Auto-update `:latest`-tagged containers on digest change. `*` |
| `SENTINEL_DB_PATH` | `/data/sentinel.db` | BoltDB database path |
| `SENTINEL_LOG_JSON` | `true` | JSON structured logging. Set `false` for human-readable output |
| `SENTINEL_IMAGE_CLEANUP` | `true` | Remove old images after successful updates. `*` |
| `SENTINEL_SCHEDULE` | _(empty)_ | Cron expression for scan timing (e.g. `0 2 * * *`). Overrides poll interval when set. `*` |
| `SENTINEL_ROLLBACK_POLICY` | _(empty)_ | Policy to set on a container after rollback (e.g. `pinned`), to prevent retry loops |
| `SENTINEL_MAINTENANCE_WINDOW` | _(empty)_ | Time-range expression for when auto updates are applied (e.g. `02:00-06:00`, `Sat 22:00-Sun 06:00`). `*` |
| `SENTINEL_HOOKS` | `false` | Enable lifecycle hooks. `*` |
| `SENTINEL_HOOKS_WRITE_LABELS` | `false` | Write hook config to container labels for portability. `*` |
| `SENTINEL_DEPS` | `true` | Dependency-aware update ordering. `*` |
| `SENTINEL_METRICS` | `false` | Enable Prometheus metrics at `/metrics`. `*` |
| `SENTINEL_DOCKER_HOST` | _(empty)_ | Docker socket or TCP address. Overrides default socket path |
| `SENTINEL_DOCKER_TLS_CERT` | _(empty)_ | TLS client certificate for Docker socket proxy |
| `SENTINEL_DOCKER_TLS_KEY` | _(empty)_ | TLS client key for Docker socket proxy |
| `SENTINEL_DOCKER_TLS_CA` | _(empty)_ | TLS CA certificate for Docker socket proxy |

---

## Web & Authentication

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_WEB_ENABLED` | `true` | Enable web dashboard and API |
| `SENTINEL_WEB_PORT` | `8080` | Web dashboard listen port |
| `SENTINEL_AUTH_ENABLED` | _(auto)_ | Force auth on (`true`) or off (`false`). Omit to auto-detect: enabled when users exist |
| `SENTINEL_SESSION_EXPIRY` | `720h` | Session lifetime (30 days) |
| `SENTINEL_COOKIE_SECURE` | `true` | Set `Secure` flag on session cookies. Disable for HTTP-only setups |
| `SENTINEL_TLS_CERT` | _(empty)_ | TLS certificate file path (PEM). Must be set with `SENTINEL_TLS_KEY` |
| `SENTINEL_TLS_KEY` | _(empty)_ | TLS private key file path (PEM). Must be set with `SENTINEL_TLS_CERT` |
| `SENTINEL_TLS_AUTO` | `false` | Generate a self-signed TLS certificate on startup |
| `SENTINEL_WEBAUTHN_RPID` | _(empty)_ | WebAuthn Relying Party ID (e.g. `sentinel.example.com`). Requires `SENTINEL_WEBAUTHN_ORIGINS` |
| `SENTINEL_WEBAUTHN_DISPLAY_NAME` | `Docker-Sentinel` | WebAuthn display name shown by authenticators |
| `SENTINEL_WEBAUTHN_ORIGINS` | _(empty)_ | Allowed WebAuthn origins, comma-separated (e.g. `https://sentinel.example.com`) |

---

## OIDC / Single Sign-On

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_OIDC_PROVIDER` | _(empty)_ | OpenID Connect issuer URL (e.g. `https://auth.example.com`) |
| `SENTINEL_OIDC_CLIENT_ID` | _(empty)_ | OAuth2 client ID |
| `SENTINEL_OIDC_CLIENT_SECRET` | _(empty)_ | OAuth2 client secret |
| `SENTINEL_OIDC_REDIRECT_URL` | _(empty)_ | Redirect URI after login (e.g. `https://sentinel.example.com/api/auth/oidc/callback`) |
| `SENTINEL_OIDC_AUTO_CREATE` | `false` | Auto-create user accounts on first OIDC login |
| `SENTINEL_OIDC_DEFAULT_ROLE` | `viewer` | Role assigned to auto-created OIDC users |

---

## Legacy Notifications

These variables are still supported. The web UI (**Settings > Notifications**) is recommended for new setups and supports all eleven providers.

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_GOTIFY_URL` | _(empty)_ | Gotify server URL |
| `SENTINEL_GOTIFY_TOKEN` | _(empty)_ | Gotify application token |
| `SENTINEL_WEBHOOK_URL` | _(empty)_ | Webhook URL for JSON POST notifications |
| `SENTINEL_WEBHOOK_HEADERS` | _(empty)_ | Custom webhook headers, comma-separated `Key:Value` pairs |

---

## Cluster

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `SENTINEL_MODE` | _(auto)_ | Instance role: `server` or `agent`. Omit for standalone |
| `SENTINEL_CLUSTER` | `false` | Enable cluster mode on a server instance (starts gRPC listener) |
| `SENTINEL_CLUSTER_PORT` | `9443` | gRPC listen port (server) or connect port (agent) |
| `SENTINEL_CLUSTER_DIR` | `/data/cluster` | Directory for mTLS certificates and cluster state |
| `SENTINEL_SERVER_ADDR` | _(empty)_ | Server gRPC address for agents (`host:port`). Required in agent mode |
| `SENTINEL_ENROLL_TOKEN` | _(empty)_ | One-time enrollment token for agent registration (from the server Cluster page) |
| `SENTINEL_HOST_NAME` | _(empty)_ | Display name for this host in the cluster view |
| `SENTINEL_GRACE_PERIOD_OFFLINE` | `30m` | Time an agent can be offline before it enters autonomous mode |

---

## Notes

- Variables marked `*` can be changed at runtime via **Settings** without restarting the container.
- **Duration format:** Go duration strings — e.g. `30s`, `5m`, `6h`, `168h`.
- **Cron format:** standard 5-field (`minute hour dom month dow`) or 6-field with an optional leading seconds field. Uses [robfig/cron v3](https://github.com/robfig/cron).
