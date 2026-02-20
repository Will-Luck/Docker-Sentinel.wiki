# Upgrade Guide

---

## General Procedure

```bash
docker pull ghcr.io/will-luck/docker-sentinel:latest
docker stop sentinel && docker rm sentinel
# re-run with the same flags and volumes
docker run -d --name sentinel ... -v sentinel-data:/data ...
```

On startup, Sentinel automatically migrates the BoltDB schema to the current version.

---

## Data Persistence

All state lives in the `/data` volume.

| Path | Contents |
| --- | --- |
| `/data/sentinel.db` | BoltDB — containers, policies, hooks, settings |
| `/data/cluster/` | mTLS certificates (server CA, agent certs) |
| `/data/settings.json` | Persisted settings (if applicable) |

Rules:

- Always use a **named volume** (`-v sentinel-data:/data`), never a bind-mount to a temporary path.
- Back up the volume before a major version upgrade:

  ```bash
  docker cp sentinel:/data /backup/sentinel-data
  ```

---

## Sentinel Self-Update

The **About** page (**Settings > About**) has a **Self-Update** button. When clicked, Sentinel launches an ephemeral helper container that pulls the new image and recreates the Sentinel container in place.

To opt a Sentinel container out of self-update (e.g. if managed externally), add the label:

```yaml
labels:
  sentinel.self: "true"
```

---

## Breaking Changes

| Change | Detail |
| --- | --- |
| `SENTINEL_CRON` renamed | Use `SENTINEL_SCHEDULE`. The old name may still function as an alias, but migrate to the new name. |
| Hook API route change | Routes changed from `/api/hooks/{id}` to `/api/hooks/{container}` and `/api/hooks/{container}/{phase}`. Update any automation targeting the old paths. |

---

## Cluster Upgrades

1. Upgrade the **server** first.
2. Upgrade each **agent** in turn.
3. Agents reconnect automatically after restart — no re-enrolment required.
4. mTLS certificates are preserved in the agent volume.

---

## Docker Compose

```bash
docker compose pull
docker compose up -d
```

Compose handles the stop/remove/recreate cycle. The named volume is preserved automatically.
