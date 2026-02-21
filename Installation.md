# Installation

## Requirements

- Docker 19.03 or later on a Linux host
- Docker socket accessible (default `/var/run/docker.sock`)
- A free port for the web dashboard (default `8080`)

---

## Docker Run

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  willluck/docker-sentinel:latest
```

Also available from GHCR: `ghcr.io/will-luck/docker-sentinel:latest`

Image tags use the bare version number — `2.3.1`, not `v2.3.1`.

---

## Docker Compose

```yaml
services:
  sentinel:
    image: ghcr.io/will-luck/docker-sentinel:latest
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - sentinel-data:/data
    ports:
      - "8080:8080"
    environment:
      SENTINEL_POLL_INTERVAL: "6h"
      SENTINEL_DEFAULT_POLICY: "manual"
      SENTINEL_LOG_JSON: "true"

volumes:
  sentinel-data:
```

---

## Docker Swarm

Sentinel must run on a **manager node** to access the Docker socket and manage Swarm services. It auto-detects Swarm mode on startup.

### `docker service create`

```bash
docker service create \
  --name sentinel \
  --constraint node.role==manager \
  --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock,ro=true \
  --mount type=volume,src=sentinel-data,dst=/data \
  --publish published=8080,target=8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

### `docker stack deploy`

```yaml
services:
  sentinel:
    image: ghcr.io/will-luck/docker-sentinel:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - sentinel-data:/data
    ports:
      - "8080:8080"
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

volumes:
  sentinel-data:
```

```bash
docker stack deploy -c docker-compose.yml sentinel
```

---

## Data Volume

All state is stored under `/data`. Use a named volume or a bind mount — never a path that may be removed between restarts.

| Path | Contents |
| ---- | -------- |
| `/data/sentinel.db` | BoltDB — container state, snapshots, history, queue, settings |
| `/data/cluster/` | mTLS certificates and cluster state (cluster mode only) |

---

## First-Run Setup

On first start, navigate to `http://host:8080` — the setup wizard opens automatically and is available for **5 minutes**.

1. **Role** — choose **Server** for standalone or primary node; choose **Agent** if this instance will connect to an existing server in cluster mode.
2. **Account** — create the admin account. Password requirements: minimum 8 characters, must include at least one letter and one digit.
3. **Settings** — configure the default update policy, poll interval, and (for Server mode) whether to enable cluster mode.
4. **Complete** — the wizard closes and redirects to the login page.

If the 5-minute window expires before setup is completed, restart the container to open a new window.

---

## Updating

```bash
docker pull willluck/docker-sentinel:latest
docker stop docker-sentinel
docker rm docker-sentinel
# re-run the original docker run command
```

Sentinel automatically migrates the BoltDB schema on startup — no manual database changes are required.

Alternatively, use the **Self-Update** button on **Settings > About**. Sentinel launches an ephemeral helper container that pulls the new image and recreates itself in place.

---

## Building from Source

Requires Go 1.24+, Docker, and golangci-lint.

```bash
make build    # Binary to bin/sentinel
make test     # Tests with race detector
make lint     # golangci-lint
make docker   # Docker image
```
