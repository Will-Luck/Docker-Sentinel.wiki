# Installation

Docker-Sentinel is distributed as a Docker image and as standalone binaries. This page covers all installation methods.

## Docker Hub

The official image is hosted on Docker Hub at `willluck/docker-sentinel`.

### Basic Installation

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

### Flag Explanation

| Flag | Description |
|------|-------------|
| `-d` | Run container in detached mode (background) |
| `--name docker-sentinel` | Assign container name for easy management |
| `--restart unless-stopped` | Automatically restart container on boot or Docker daemon restart |
| `-v /var/run/docker.sock:/var/run/docker.sock:ro` | Mount Docker socket (read-only) so Sentinel can manage containers |
| `-v sentinel-data:/data` | Create named volume for persistent database and configuration |
| `-p 8080:8080` | Expose web dashboard on port 8080 (change left side to use different port) |
| `willluck/docker-sentinel:latest` | Image repository and tag |

### Configuration Variables

Add environment variables with `-e` to customise behaviour:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -e SENTINEL_POLL_INTERVAL=6h \
  -e SENTINEL_GRACE_PERIOD=30s \
  -e SENTINEL_DEFAULT_POLICY=manual \
  willluck/docker-sentinel:latest
```

Common variables:

- `SENTINEL_POLL_INTERVAL` — how often to scan for updates (default: `6h`)
- `SENTINEL_GRACE_PERIOD` — wait time after update before health check (default: `30s`)
- `SENTINEL_DEFAULT_POLICY` — policy for unlabelled containers: `auto`, `manual`, or `pinned` (default: `manual`)
- `SENTINEL_WEB_PORT` — web dashboard port inside container (default: `8080`)

See the [Configuration](Configuration) wiki page for the full list of variables.

## GitHub Container Registry

Docker-Sentinel is also published to GHCR as an alternative to Docker Hub:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

GHCR images are built from the same CI pipeline as Docker Hub and are byte-for-byte identical. Use GHCR if:

- You want to avoid Docker Hub rate limits
- You prefer GitHub's infrastructure
- Your network has better connectivity to GitHub

## Docker Volumes

Sentinel uses a single persistent volume mounted at `/data` inside the container.

### Named Volume (Recommended)

The recommended approach is to use a Docker named volume:

```bash
-v sentinel-data:/data
```

This creates a volume managed by Docker at `/var/lib/docker/volumes/sentinel-data/_data` on the host. Docker handles ownership and permissions automatically.

### Bind Mount

Alternatively, you can use a bind mount to an explicit host path:

```bash
-v /opt/docker/sentinel:/data
```

Ensure the directory exists and is writable before starting the container:

```bash
sudo mkdir -p /opt/docker/sentinel
sudo chown -R 1000:1000 /opt/docker/sentinel  # Adjust UID/GID if needed
```

### What Gets Stored

The `/data` volume contains:

- `sentinel.db` — BoltDB database with container state, snapshots, history, queue, and settings
- (Future) TLS certificates if using built-in HTTPS

All runtime configuration can be changed via the web UI and is persisted to the database. Environment variables only set initial defaults.

## First Run

On first visit to `http://localhost:8080`, you'll be redirected to `/setup` where you create an admin account.

### Setup Page

The setup wizard prompts for:

1. **Username** — admin username (alphanumeric, 3-32 characters)
2. **Password** — admin password (minimum 12 characters)
3. **Authentication method** — choose password, passkey (WebAuthn), or both

After creating the admin account, you'll be redirected to the login page.

### WebAuthn / Passkey Setup

If you selected passkey authentication, you'll be prompted to register a passkey during setup. Supported authenticators include:

- Hardware security keys (YubiKey, etc.)
- Biometric sensors (fingerprint, face recognition)
- Platform authenticators (Windows Hello, Touch ID, etc.)

Passkeys provide passwordless authentication and are more secure than passwords. You can add additional passkeys or fallback to password authentication later from the user settings page.

## Building from Source

### Requirements

- **Go 1.24 or later** — [download here](https://go.dev/dl/)
- **Docker** — for building the container image (optional)
- **golangci-lint** — for linting (optional, only needed for development)

### Clone Repository

```bash
git clone https://github.com/Will-Luck/Docker-Sentinel.git
cd Docker-Sentinel
```

### Build Binary

```bash
make build
```

This produces a binary at `bin/sentinel`. Run it directly:

```bash
./bin/sentinel
```

### Build Docker Image

```bash
make docker
```

This builds a multi-stage Docker image tagged as `docker-sentinel:dev` (or with the current git tag if available).

### Run Tests

```bash
make test
```

Runs the full test suite with race detector enabled.

### Lint

```bash
make lint
```

Runs golangci-lint across the codebase. Requires [golangci-lint](https://golangci-lint.run/usage/install/) to be installed.

### Makefile Targets

| Target | Description |
|--------|-------------|
| `build` | Build binary to `bin/sentinel` |
| `test` | Run tests with race detector |
| `test-ci` | Run tests without race detector (for Alpine CI) |
| `lint` | Run golangci-lint |
| `docker` | Build Docker image |
| `clean` | Remove build artefacts |

## Updating

### Docker Image Update

To update to a newer version of Docker-Sentinel:

1. Pull the latest image:

   ```bash
   docker pull willluck/docker-sentinel:latest
   ```

2. Stop and remove the existing container:

   ```bash
   docker stop docker-sentinel
   docker rm docker-sentinel
   ```

3. Start a new container with the same command you used originally:

   ```bash
   docker run -d \
     --name docker-sentinel \
     --restart unless-stopped \
     -v /var/run/docker.sock:/var/run/docker.sock:ro \
     -v sentinel-data:/data \
     -p 8080:8080 \
     willluck/docker-sentinel:latest
   ```

Your database and configuration are preserved in the `sentinel-data` volume.

### Self-Update

Docker-Sentinel can update itself automatically if you label the container with an update policy:

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -l sentinel.policy=manual \
  willluck/docker-sentinel:latest
```

Sentinel will detect its own image as updatable and add it to the queue or auto-update list (depending on the policy). Self-updating a running container orchestrator is supported and tested.

To prevent Sentinel from updating itself, add the `sentinel.self` label:

```bash
-l sentinel.self=true
```

### Version Pinning

To stay on a specific version, use a tagged image instead of `:latest`:

```bash
willluck/docker-sentinel:v1.0.0
```

See [GitHub Releases](https://github.com/Will-Luck/Docker-Sentinel/releases) for available versions.

## Troubleshooting

### Container Won't Start

Check logs:

```bash
docker logs docker-sentinel
```

Common issues:

- **Permission denied on Docker socket** — ensure the socket mount is correct and the container user has access
- **Port already in use** — change the host port in `-p 8080:8080` (e.g., `-p 9090:8080`)
- **Database locked** — only one Sentinel instance can use the database at a time; ensure no other instances are running

### Cannot Access Web Dashboard

Verify the container is running and the port is exposed:

```bash
docker ps | grep docker-sentinel
```

If the container is running but you cannot access `http://localhost:8080`, check:

- Firewall rules (UFW, iptables, etc.)
- Docker bridge networking (try accessing from the Docker host, not remotely)
- Port binding (ensure `-p 8080:8080` is present in `docker ps` output)

### Database Corruption

If Sentinel fails to start due to database corruption, you can reset the database by removing the volume:

```bash
docker stop docker-sentinel
docker volume rm sentinel-data
docker start docker-sentinel
```

**Warning:** This deletes all container history, snapshots, and settings. You'll need to complete the setup wizard again.

## Next Steps

- [Configuration](Configuration) — full list of environment variables and runtime settings
- [Container Labels](Container-Labels) — set per-container update policies
- [Notifications](Notifications) — configure Gotify, Slack, Discord, and more
- [REST API](REST-API) — integrate Sentinel with other tools
