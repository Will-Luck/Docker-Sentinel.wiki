# Installation

## Requirements

- Docker 19.03 or later on a Linux host
- Docker socket accessible (default `/var/run/docker.sock`)
- A free port for the web dashboard (default `8080`)

## Method 1: Docker Run

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

Also available from Docker Hub: `willluck/docker-sentinel:latest`

## Method 2: Docker Compose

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

volumes:
  sentinel-data:
```

## Method 3: Docker Swarm

Deploy on a manager node. Sentinel must run on a manager to access the Docker socket and manage Swarm services.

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
      placement:
        constraints:
          - node.role == manager
      replicas: 1

volumes:
  sentinel-data:
```

Deploy with: `docker stack deploy -c docker-compose.yml sentinel`

## Volume

Sentinel stores all state in a single volume at `/data`:

| Path | Contents |
| ---- | -------- |
| `/data/sentinel.db` | BoltDB database (container state, snapshots, history, queue, settings) |
| `/data/cluster/` | mTLS certificates and cluster state (cluster mode only) |

Use a named volume (`sentinel-data:/data`) or a bind mount (`/opt/sentinel:/data`).

## First-Run Setup

On first start, navigate to `http://host:8080/setup` to create the admin account. The setup wizard:

1. Prompts for a username (3–32 alphanumeric characters) and password (minimum 12 characters)
2. Creates the admin account and redirects to the login page

The `/setup` endpoint is only accessible while no users exist. It is unavailable once the first account is created. If you miss the window, remove the database and restart.
