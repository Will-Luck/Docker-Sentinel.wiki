# Docker-Sentinel

Docker-Sentinel is a container update orchestrator with a built-in web dashboard. It monitors your Docker containers for available updates, manages update queues, and provides a modern UI for approval workflows and container health monitoring.

## Key Features

- **Intelligent update orchestration** with auto, manual, and pinned policies
- **Web dashboard** with real-time updates, stack grouping, and filtering
- **Registry intelligence** including credential management and GHCR fallback for rate-limited Docker Hub images
- **Multi-provider notifications** supporting Gotify, Apprise, webhooks, and more
- **Snapshot and rollback** capabilities with full container state preservation
- **REST API** for automation and integration
- **WebAuthn authentication** with passkey support and built-in TLS

## Documentation

### Getting Started
- [[Installation]] - Docker setup, pulling from GHCR, building from source
- [[Configuration]] - Environment variables and runtime settings
- [[Authentication]] - User management, sessions, passkeys, and TLS configuration

### Core Features
- [[Update Policies]] - Auto, manual, and pinned policies with container labels
- [[Registry Management]] - Credentials, rate limit handling, and GHCR alternatives
- [[Notifications]] - Seven notification providers with lifecycle events and daily digest
- [[Web Dashboard]] - Dashboard overview, stack grouping, filters, and bulk actions

### Reference
- [[REST API]] - Complete API reference for automation
- [[Screenshots]] - Visual tour of the dashboard and key features

## Quick Start

```bash
docker run -d \
  --name sentinel \
  -p 8080:8080 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v sentinel-data:/data \
  ghcr.io/will-luck/docker-sentinel:latest
```

Visit `http://localhost:8080` to access the dashboard. Default credentials are created on first run (check logs for initial setup).

## Project Links

- **Repository**: [github.com/Will-Luck/Docker-Sentinel](https://github.com/Will-Luck/Docker-Sentinel)
- **Container Registry**: [ghcr.io/will-luck/docker-sentinel](https://ghcr.io/will-luck/docker-sentinel)
- **Issue Tracker**: [GitHub Issues](https://github.com/Will-Luck/Docker-Sentinel/issues)

## License

Docker-Sentinel is open source software licensed under the MIT License.
