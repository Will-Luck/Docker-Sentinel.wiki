# Installation

## Docker (recommended)

Images are published to both Docker Hub and GitHub Container Registry for `linux/amd64` and `linux/arm64`.

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  --stop-timeout 120 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  willluck/docker-sentinel:latest
```

With optional cluster and maintenance settings:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  --stop-timeout 120 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -p 9443:9443 \
  -e SENTINEL_POLL_INTERVAL=6h \
  -e SENTINEL_MAINTENANCE_WINDOW=02:00-06:00 \
  -e SENTINEL_CLUSTER_ADVERTISE=sentinel.example.com,10.0.1.50 \
  willluck/docker-sentinel:latest
```

Or using GHCR:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  --stop-timeout 120 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  ghcr.io/will-luck/docker-sentinel:latest
```

### Required mounts

| Mount | Purpose |
|-------|---------|
| `/var/run/docker.sock` | Docker API access. Use `:ro` unless you need Sentinel to update containers. |
| `/data` | Persistent database and cluster certificates. Use a named volume. |

### Ports

| Port | Purpose |
|------|---------|
| `8080` | Web dashboard and REST API (configurable via `SENTINEL_WEB_PORT`) |
| `9443` | gRPC cluster port (only needed in cluster mode, configurable via `SENTINEL_CLUSTER_PORT`) |

### Stop grace period

Sentinel keeps a journal of every container it is replacing, so it can finish or undo an update after a crash. Give it time to finish an update when it is stopped: `--stop-timeout 120` with `docker run`, or `stop_grace_period: 2m` in compose (it waits up to two minutes for updates in flight).

### Self-skip label

The official image includes `sentinel.self=true` so Sentinel will not attempt to update itself. If you build your own image, add this label to your `docker run` command:

```bash
-l sentinel.self=true
```

## Docker Compose

```yaml
services:
  sentinel:
    image: willluck/docker-sentinel:latest
    container_name: docker-sentinel
    restart: unless-stopped
    stop_grace_period: 2m
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - sentinel-data:/data
    environment:
      SENTINEL_POLL_INTERVAL: 6h
      SENTINEL_DEFAULT_POLICY: manual
    labels:
      sentinel.self: "true"

volumes:
  sentinel-data:
```

## Binary

Pre-built binaries are available from [GitHub Releases](https://github.com/Will-Luck/Docker-Sentinel/releases) for the following platforms:

| OS | Architecture | Binary name |
|----|-------------|-------------|
| Linux | amd64 | `docker-sentinel-linux-amd64` |
| Linux | arm64 | `docker-sentinel-linux-arm64` |
| Linux | arm/v7 | `docker-sentinel-linux-arm-v7` |
| macOS | amd64 | `docker-sentinel-darwin-amd64` |
| macOS | arm64 (Apple Silicon) | `docker-sentinel-darwin-arm64` |

Download and run:

```bash
curl -LO https://github.com/Will-Luck/Docker-Sentinel/releases/latest/download/docker-sentinel-linux-amd64
chmod +x docker-sentinel-linux-amd64
./docker-sentinel-linux-amd64
```

macOS binaries need macOS 13 or later.

The binary connects to the Docker socket at `/var/run/docker.sock` by default. Override with `SENTINEL_DOCKER_SOCK`.

## Building from Source

Requires Go 1.26 or later (which fetches go1.27.2 through `GOTOOLCHAIN=auto`) and esbuild (installed automatically by the Makefile).

```bash
git clone https://github.com/Will-Luck/Docker-Sentinel.git
cd Docker-Sentinel
make build
```

This bundles the frontend assets (JS/CSS via esbuild) and compiles the Go binary to `bin/sentinel`.

### Makefile targets

| Target | Description |
|--------|-------------|
| `make build` | Bundle frontend and build the binary |
| `make frontend` | Bundle JS and CSS only (esbuild) |
| `make test` | Run tests with race detector |
| `make test-ci` | Run tests without race detector (for Alpine/musl) |
| `make lint` | Run golangci-lint |
| `make docker` | Build Docker image locally |

### Building the Docker image

```bash
make docker
# Or manually:
docker build \
  --build-arg VERSION=dev \
  --build-arg COMMIT=$(git rev-parse --short HEAD) \
  -t docker-sentinel:dev .
```

The Dockerfile uses a two-stage build: `golang:1.27-alpine` for compilation, `alpine:3.24` for the final image.

## Setup Wizard

On first visit to the web UI, Sentinel presents a setup wizard. You must create an admin account before accessing the dashboard. This account is stored in the persistent database at `/data/sentinel.db`.

To disable authentication entirely (not recommended), set `SENTINEL_AUTH_ENABLED=false`.

## Next Steps

- [Configuration Reference](Configuration-Reference) for all environment variables
- [Docker Labels](Docker-Labels) for per-container update policies
- [Web UI Guide](Web-UI-Guide) for a tour of the dashboard
