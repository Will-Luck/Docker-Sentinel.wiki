# Getting Started

This guide covers installing Docker-Sentinel and completing the first-time setup.

## Prerequisites

- **Docker** (19.03 or later) running on a Linux host
- **Docker socket** accessible at `/var/run/docker.sock` (or a custom path)
- A free port for the web dashboard (default: `8080`)

## Installation

### Docker Hub

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  willluck/docker-sentinel:latest
```

### GitHub Container Registry (GHCR)

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  ghcr.io/will-luck/docker-sentinel:latest
```

GHCR images are built from the same CI pipeline as Docker Hub and are byte-for-byte identical. Use GHCR if you want to avoid Docker Hub rate limits or prefer GitHub's infrastructure.

### Docker Compose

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
      - SENTINEL_POLL_INTERVAL=6h
      - SENTINEL_DEFAULT_POLICY=manual

volumes:
  sentinel-data:
```

### Flag Explanation

| Flag | Description |
|------|-------------|
| `-d` | Run container in detached mode (background) |
| `--name docker-sentinel` | Assign container name for easy management |
| `--restart unless-stopped` | Automatically restart container on boot or Docker daemon restart |
| `-v /var/run/docker.sock:/var/run/docker.sock:ro` | Mount Docker socket (read-only) so Sentinel can manage containers |
| `-v sentinel-data:/data` | Create named volume for persistent database and configuration |
| `-p 8080:8080` | Expose web dashboard on port 8080 (change left side to use a different port) |

### Binary Download

Pre-built binaries for Linux (amd64, arm64) are available on the [Releases](https://github.com/Will-Luck/Docker-Sentinel/releases) page.

1. Download the binary for your architecture
2. Make it executable: `chmod +x sentinel-linux-amd64`
3. Run it: `./sentinel-linux-amd64`

The binary needs access to the Docker socket (default `/var/run/docker.sock`). Data is stored at `/data/sentinel.db` by default -- override with `SENTINEL_DB_PATH`.

### Build from Source

Requires Go 1.24+, Docker, and golangci-lint.

```bash
git clone https://github.com/Will-Luck/Docker-Sentinel.git
cd Docker-Sentinel
make build        # Build binary to bin/sentinel
make test         # Run tests with race detector
make lint         # Run golangci-lint
make docker       # Build Docker image
```

| Makefile Target | Description |
|-----------------|-------------|
| `build` | Build binary to `bin/sentinel` |
| `test` | Run tests with race detector |
| `test-ci` | Run tests without race detector (for Alpine CI) |
| `lint` | Run golangci-lint |
| `docker` | Build Docker image |
| `clean` | Remove build artefacts |

## First Run

### Setup Wizard

When you first open Sentinel in your browser (`http://localhost:8080`), you will be redirected to the setup page where you create the initial admin account.

![Setup Wizard](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/setup.png)

1. **Open the dashboard** -- navigate to `http://<your-host>:8080`
2. **Create an admin account** -- enter a username (3-32 alphanumeric characters) and password (minimum 12 characters)
3. **Log in** -- you will be redirected to the login page

![Login Page](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/login.png)

The `/setup` endpoint is only accessible when no users exist in the system. After the first user is created, it redirects to the login page.

### What Happens on First Start

- Sentinel connects to the Docker socket and enumerates all containers
- Each container is assigned the [default policy](Update-Policies) (`manual` unless changed via `SENTINEL_DEFAULT_POLICY`)
- The BoltDB database is created at the configured path (default `/data/sentinel.db`)
- The web dashboard starts on the configured port (default `8080`)
- The first scan is scheduled according to `SENTINEL_POLL_INTERVAL`

### Docker Volumes

Sentinel uses a single persistent volume mounted at `/data` inside the container. This contains:

- `sentinel.db` -- BoltDB database with container state, snapshots, history, queue, and settings
- TLS certificates if using built-in HTTPS (`SENTINEL_TLS_AUTO=true`)

**Named volume (recommended):**
```bash
-v sentinel-data:/data
```

**Bind mount (alternative):**
```bash
-v /opt/docker/sentinel:/data
```

Ensure the directory exists and is writable before starting the container.

## Updating

### Self-Update

Docker-Sentinel can update itself. Unless the `sentinel.self=true` label is set (which disables self-update), Sentinel will detect its own image as updatable and process it according to the assigned policy.

```bash
# Sentinel will auto-update itself
docker run -d \
  --name docker-sentinel \
  -l sentinel.policy=auto \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest

# Prevent Sentinel from updating itself
docker run -d \
  --name docker-sentinel \
  -l sentinel.self=true \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

You can also trigger a self-update from the dashboard or via the [REST API](REST-API) (`POST /api/self-update`).

### Manual Update

```bash
docker pull willluck/docker-sentinel:latest
docker stop docker-sentinel
docker rm docker-sentinel
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

Your database and configuration are preserved in the `sentinel-data` volume.

### Version Pinning

To stay on a specific version, use a tagged image instead of `:latest`:

```bash
willluck/docker-sentinel:v2.0.0
```

See [GitHub Releases](https://github.com/Will-Luck/Docker-Sentinel/releases) for available versions.

## Swarm Mode

Docker-Sentinel automatically detects Docker Swarm when deployed on a manager node. No extra configuration or environment variables are needed -- if the Docker socket belongs to a Swarm manager, Sentinel will discover and manage Swarm services alongside standalone containers.

Swarm services appear in a dedicated section on the dashboard with full support for update policies, rolling updates, scaling, rollback, and notifications.

For detailed information, see [Swarm Mode](Swarm-Mode).

## Next Steps

- [Dashboard](Dashboard) -- learn the dashboard layout and features
- [Swarm Mode](Swarm-Mode) -- manage Swarm services alongside standalone containers
- [Update Policies](Update-Policies) -- understand auto, manual, and pinned policies
- [Configuration](Configuration) -- explore all environment variables
- [Notifications](Notifications) -- set up alerts for your preferred provider
- [Authentication](Authentication) -- configure multi-user access and passkeys
