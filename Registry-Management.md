# Registry Management

Docker-Sentinel provides built-in support for managing container registry credentials, tracking rate limits, and automatically discovering alternative image sources.

## Registry Credentials

### Adding Credentials

Manage registry credentials from the web UI:

1. Navigate to **Settings > Registries**
2. Click **Add Registry**
3. Choose registry type:
   - **Docker Hub** — requires username and token/password
   - **GitHub Container Registry (GHCR)** — requires GitHub username and personal access token
   - **Custom Registry** — requires registry URL, username, and password/token
4. Enter credentials
5. Click **Test** to verify authentication
6. Click **Save**

### Supported Registries

| Registry | URL Format | Authentication |
|----------|------------|----------------|
| Docker Hub | `docker.io` (implicit) | Username + token |
| GHCR | `ghcr.io` | GitHub username + PAT with `read:packages` scope |
| Gitea Container Registry | `docker.gitea.com` | Username + token |
| Custom | Any `https://` URL | Username + password/token |

### Testing Credentials

The **Test** button performs a live authentication check against the registry before saving. This prevents misconfigured credentials from causing update failures.

## Rate Limit Tracking

### Docker Hub Rate Limits

Docker Hub enforces pull rate limits:
- **Anonymous**: 100 pulls per 6 hours per IP
- **Authenticated free**: 200 pulls per 6 hours
- **Pro/Team**: 5000+ pulls per day

Sentinel automatically tracks your Docker Hub rate limit status and displays it on the dashboard.

### Dashboard Display

The main dashboard shows:
- **Remaining pulls** in the current window
- **Limit reset time** — when the quota refreshes
- **Warning indicator** if approaching limit

Rate limit information is refreshed on each scan cycle.

## Registry Source Badges

Each container on the dashboard displays a badge indicating its image source:

| Badge | Registry |
|-------|----------|
| Docker Hub | `hub.docker.com` |
| GHCR | `ghcr.io` |
| LSCR | LinuxServer.io Container Registry |
| Gitea | `docker.gitea.com` |
| Custom | User-defined registry |

These badges help identify where images are pulled from and assist with registry migration planning.

## GHCR Alternative Detection

### Automatic Discovery

Sentinel can automatically detect when a Docker Hub image has an official mirror on GitHub Container Registry (GHCR). This is useful for:
- Avoiding Docker Hub rate limits
- Faster pulls from GHCR CDN
- Supporting open-source projects with official GHCR releases

### How It Works

When viewing a container's detail panel, if Sentinel detects a GHCR alternative:
1. A **GHCR Available** indicator appears
2. The GHCR image path is displayed
3. A **Switch to GHCR** button is enabled

### One-Click Migration

To switch a container to its GHCR alternative:
1. Expand the container accordion panel
2. Click **Switch to GHCR**
3. Sentinel will:
   - Pull the GHCR image
   - Recreate the container with the new image path
   - Preserve all volumes, networks, environment variables, and labels

The migration happens immediately for auto-policy containers, or queues for approval if the policy is manual.

## Version Resolution

### Mutable Tags

Docker tags like `:latest`, `:stable`, or `:v1` are mutable — they point to different digests over time. Sentinel resolves these tags to their actual digest and version during scans.

### Dashboard Display

The dashboard shows:
- **Current tag** — as specified in container configuration (e.g., `nginx:latest`)
- **Resolved version** — actual version number behind the tag (e.g., `1.25.3`)
- **Digest** — immutable SHA256 reference

This helps track exactly which version is running, even when using mutable tags.

## Credential Security

- Credentials are stored in Sentinel's BoltDB database
- Passwords and tokens are encrypted at rest
- Web API endpoints require authentication (configurable token or basic auth)
- Credentials are never logged or exposed in dashboard UI

## Legacy Configuration

Registry credentials can also be configured via Docker secrets or environment variables:

```yaml
environment:
  - DOCKER_HUB_USERNAME=myuser
  - DOCKER_HUB_TOKEN=dckr_pat_xxxxx
  - GHCR_USERNAME=myuser
  - GHCR_TOKEN=ghp_xxxxx
```

Credentials added via the web UI take precedence over environment variables.
