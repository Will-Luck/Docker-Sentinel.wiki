# Docker-Sentinel

Docker-Sentinel is a container update orchestrator with a web dashboard. It monitors Docker containers for image updates and applies them according to per-container policies, with pre-update snapshots and automatic rollback on failure.

## Features

- **Update policies** — `auto`, `manual`, or `pinned` per container via Docker labels or the dashboard
- **Pre-update snapshots** — full `docker inspect` state stored in BoltDB before every update; exact rollback if health check fails
- **Lifecycle hooks** — run shell commands inside containers before and after updates
- **Dependency-aware ordering** — respects `sentinel.depends-on` and Compose `depends_on` labels
- **Real-time dashboard** — SSE-based live updates with stack grouping and filter pills
- **Notifications** — 7 providers: Gotify, Slack, Discord, Ntfy, Telegram, Pushover, webhook
- **Swarm support** — manages Swarm services alongside standalone containers
- **Cluster mode** — single server manages multiple Docker hosts via enrolled agents (mTLS gRPC)
- **Docker-Guardian integration** — sets `sentinel.maintenance=true` during updates so Guardian skips the container

## Quick Start

```bash
docker run -d \
  --name docker-sentinel \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

Open `http://host:8080/setup` to create the admin account.

## Wiki

| Page | Contents |
| ---- | -------- |
| [[Installation]] | Docker run, Compose, Swarm deployment; first-run setup wizard |
| [[Configuration-Reference]] | All environment variables with defaults |
| [[Docker-Labels]] | Per-container label reference with examples |
| [[Web-UI-Guide]] | Screenshot walkthrough of every dashboard page |
| [[REST-API-Reference]] | Complete REST API with methods, paths, and permissions |
| [[Authentication-and-Security]] | Sessions, passkeys, RBAC roles, CSRF, TLS |
| [[Notifications]] | 7 notification providers, event filtering, daily digest |
| [[Cluster-Mode]] | Multi-host architecture, enrollment, agent setup |
| [[Lifecycle-Hooks]] | Pre/post-update hooks, exit code 75, label persistence |
| [[Upgrade-Guide]] | Version migration, breaking changes, self-update |
| [[Troubleshooting]] | Common errors, debug steps, log messages |
