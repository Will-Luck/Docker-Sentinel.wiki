# Docker-Sentinel

[![CI](https://github.com/Will-Luck/Docker-Sentinel/actions/workflows/release.yml/badge.svg)](https://github.com/Will-Luck/Docker-Sentinel/actions/workflows/release.yml)
[![GitHub Release](https://img.shields.io/github/v/release/Will-Luck/Docker-Sentinel)](https://github.com/Will-Luck/Docker-Sentinel/releases/latest)
[![Docker Pulls](https://img.shields.io/docker/pulls/willluck/docker-sentinel)](https://hub.docker.com/r/willluck/docker-sentinel)
[![Downloads](https://img.shields.io/github/downloads/Will-Luck/Docker-Sentinel/total)](https://github.com/Will-Luck/Docker-Sentinel/releases)
[![GHCR](https://img.shields.io/badge/ghcr.io-docker--sentinel-blue?logo=github)](https://github.com/Will-Luck/Docker-Sentinel/pkgs/container/docker-sentinel)

**Docker-Sentinel** is a container update orchestrator with a web dashboard, written in Go. It replaces Watchtower with per-container update policies, pre-update snapshots, post-update health validation, automatic rollback, and real-time notifications.

![Docker-Sentinel Dashboard](https://raw.githubusercontent.com/Will-Luck/Docker-Sentinel/main/docs/screenshots/dashboard.png)

## Why Docker-Sentinel?

- **Per-container control** -- choose auto, manual, or pinned update policies for every container individually, rather than all-or-nothing updates
- **Safe updates** -- every update is preceded by a full snapshot and followed by a health check, with automatic rollback on failure
- **Web dashboard** -- manage everything from a real-time browser UI with SSE-powered live updates
- **Registry intelligence** -- digest comparison for `:latest` tags, semver discovery, GHCR alternative detection, and rate limit tracking
- **Flexible notifications** -- 7 providers (Gotify, Slack, Discord, Ntfy, Telegram, Pushover, webhooks) with per-event filtering and daily digest
- **Lifecycle hooks** -- run custom commands before or after updates for backups, cache warming, or conditional skips
- **Prometheus metrics** -- 10 metrics at `/metrics` for observability dashboards
- **Dependency-aware** -- topological sort ensures dependencies update before their dependents

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Getting-Started) | Prerequisites, Docker run, first-time setup |
| [Dashboard](Dashboard) | Overview of the web dashboard, filters, bulk actions |
| [Swarm Mode](Swarm-Mode) | Swarm service management, scaling, rollback |
| [Update Policies](Update-Policies) | Auto, manual, pinned -- how to set and what they do |
| [Pending Updates](Pending-Updates) | Approve, reject, or ignore queued updates |
| [History & Logs](History-and-Logs) | Update history and activity log |
| [Configuration](Configuration) | All environment variables and runtime settings |
| [Notifications](Notifications) | 7 providers, event filtering, daily digest |
| [Authentication](Authentication) | Users, passkeys, API tokens, TLS |
| [Container Labels](Container-Labels) | Docker labels for policies, dependencies, and more |
| [Advanced Features](Advanced-Features) | Hooks, metrics, cron, dependency ordering, image cleanup |
| [REST API](REST-API) | Full endpoint reference with curl examples |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/Will-Luck/Docker-Sentinel/issues)
- **Releases:** [GitHub Releases](https://github.com/Will-Luck/Docker-Sentinel/releases)
- **Docker Hub:** [willluck/docker-sentinel](https://hub.docker.com/r/willluck/docker-sentinel)
- **GHCR:** [ghcr.io/will-luck/docker-sentinel](https://github.com/Will-Luck/Docker-Sentinel/pkgs/container/docker-sentinel)
