# Troubleshooting

---

## Quick Reference

| Symptom | Cause | Fix |
| --- | --- | --- |
| Setup wizard expired | 5-minute window elapsed | Restart the container to open a new window |
| "permission denied" on Docker socket | Socket not mounted or wrong permissions | Mount with `-v /var/run/docker.sock:/var/run/docker.sock:ro` |
| No containers shown | Docker socket not accessible | Verify the mount and that the process inside the container can read the socket |
| Updates not detected | Grace period not elapsed or poll interval too long | Check `SENTINEL_POLL_INTERVAL` and `SENTINEL_GRACE_PERIOD` |
| Rate limit warnings | Docker Hub API rate limiting | Add registry credentials in **Settings > Registries**, or use GHCR mirrors |
| Agent won't connect | Wrong server address or token expired | Verify `SENTINEL_SERVER_ADDR` includes the port (e.g. `192.168.1.60:9443`); generate a new token |
| Agent shows "disconnected" | Network issue or server restarted | Agent auto-reconnects with exponential backoff; check firewall allows port 9443 |
| Agent in autonomous mode | Offline longer than `SENTINEL_GRACE_PERIOD_OFFLINE` | Agent is operating independently and will sync when the connection is restored |
| WebAuthn not working | RPID not configured | Set `SENTINEL_WEBAUTHN_RPID` to your domain and `SENTINEL_WEBAUTHN_ORIGINS` to your URL |
| CSRF errors | Missing `X-CSRF-Token` header | Read the `sentinel_csrf` cookie and send its value as the `X-CSRF-Token` header; Bearer token requests are exempt |
| Container stuck in "updating" | Update process crashed | Restart Sentinel; maintenance labels are cleared on the next scan |

---

## Debug Steps

1. **Check logs**

   ```bash
   docker logs sentinel
   ```

2. **Enable JSON logging** — enabled by default (`SENTINEL_LOG_JSON=true`). Set to `false` for human-readable output.

3. **About page** — **Settings > About** shows version, uptime, runtime stats, and integration status.

4. **API health check**

   ```bash
   curl http://localhost:8080/api/about
   ```

5. **Agent logs**

   ```bash
   docker logs sentinel-agent
   ```

   Look for enrollment, connection, and heartbeat messages.

6. **Prometheus metrics** — enable with `SENTINEL_METRICS=true`, then scrape `/metrics`.

---

## Common Log Messages

| Message | Meaning |
| --- | --- |
| `wizard server listening` | First-run setup mode — navigate to `/setup` |
| `scheduler started` | Normal operation; scanning will begin per the configured schedule |
| `enrollment complete` | Agent successfully enrolled with the server |
| `channel established` | Agent gRPC stream connected |
| `entering autonomous mode` | Agent lost connection and is operating independently |
| `state report accepted` | Agent state successfully synced to the server |

---

## Rate Limiting

### Docker Hub Rate Limits

Docker Hub enforces pull rate limits:

| Account Type | Limit |
| --- | --- |
| Anonymous | 100 pulls per 6 hours per IP |
| Authenticated (free) | 200 pulls per 6 hours |
| Pro/Team | 5,000+ pulls per day |

### Checking Your Rate Limit Status

From the dashboard, the **Rate Limits** stat card shows your remaining quota. You can also check via the API:

```bash
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/ratelimits
```

### Adding Registry Credentials

Authenticated requests get higher rate limits. Add Docker Hub credentials from **Settings > Registries**:

1. Click **Add Registry**
2. Select **Docker Hub**
3. Enter your Docker Hub username and access token (not your password -- create a token at [hub.docker.com/settings/security](https://hub.docker.com/settings/security))
4. Click **Test** to verify
5. Click **Save**

### Switching to GHCR

For Docker Hub images that have GitHub Container Registry mirrors, Sentinel can automatically detect and offer one-click migration. This avoids Docker Hub rate limits entirely. See [Container Detail](Container-Detail#ghcr-alternative).

## Local Images

Sentinel cannot check registries for locally-built images (images built with `docker build` that have not been pushed to any registry).

### Symptoms

- Container shows "No registry found" or "Registry check failed"
- No update available indicator despite rebuilding the image locally

### Solution

Local images are expected to show no updates. If you want Sentinel to ignore them, set the policy to `pinned`:

```bash
docker run -d --label sentinel.policy=pinned --name myapp myapp:latest
```

## Registry Errors

### Authentication Failures

If Sentinel cannot authenticate with a registry:

1. Navigate to **Settings > Registries**
2. Click **Test** next to the failing credential
3. Check the error message
4. Verify the username and token/password are correct
5. For GHCR, ensure the personal access token has `read:packages` scope

### Private Registries

Sentinel supports private registries. Add credentials from **Settings > Registries** with the full registry URL (e.g. `registry.example.com`).

Ensure the registry URL matches the image reference in your containers. For example, if your container uses `registry.example.com/myapp:latest`, the credential must be registered for `registry.example.com`.

## No Updates Detected

### Using `:latest` Tag

For containers using `:latest` or other mutable tags, Sentinel performs digest comparison:

1. It queries the registry for the current digest of the tag
2. It compares this against the digest of the locally running image
3. If they differ, an update is available

This means Sentinel detects updates even when the tag name hasn't changed.

### Using Semver Tags

For containers using versioned tags (e.g. `postgres:16.1`), Sentinel performs semver discovery:

1. It queries the registry for all available tags
2. It filters for tags matching the same major version pattern
3. If a newer compatible version exists, an update is available

### Common Reasons for "No Updates"

- The image is genuinely up to date
- The image is from a registry Sentinel cannot access (check registry credentials)
- The container is set to `pinned` policy (Sentinel skips it entirely)
- The container uses a locally-built image with no registry presence

## Container Won't Update

### Check the Policy

Verify the container's update policy:

```bash
curl -H "Authorization: Bearer <token>" \
  https://sentinel.example.com/api/containers/mycontainer
```

- `pinned` -- Sentinel never checks or updates this container
- `manual` -- updates are queued and require approval on the [Pending Updates](Pending-Updates) page
- `auto` -- updates should happen automatically. If they aren't, check the logs

### Check for Maintenance Label

If `sentinel.maintenance=true` is stuck on a container (e.g. from a previous interrupted update), Sentinel may skip it:

```bash
docker inspect --format '{{index .Config.Labels "sentinel.maintenance"}}' mycontainer
```

Remove a stuck maintenance label:

```bash
# Recreate the container without the label, or use the dashboard rollback
```

### Check Container Filters

If you have configured container name filters in **Settings > Scanning**, ensure your container is not being excluded.

### Check Logs

```bash
docker logs docker-sentinel 2>&1 | grep mycontainer
```

## WebAuthn Not Working

### RPID Must Match Domain

The `SENTINEL_WEBAUTHN_RPID` must match the domain where users access Sentinel. For example:

- Accessing via `https://sentinel.example.com` -> `RPID=sentinel.example.com`
- Accessing via `https://192.168.1.100:8080` -> `RPID=192.168.1.100`

### Origins Must Be Configured

`SENTINEL_WEBAUTHN_ORIGINS` must include the full URL (with scheme) that users access:

```bash
# Correct
-e SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com

# Wrong (missing scheme)
-e SENTINEL_WEBAUTHN_ORIGINS=sentinel.example.com
```

For multiple access points:

```bash
-e SENTINEL_WEBAUTHN_ORIGINS=https://sentinel.example.com,https://192.168.1.100:8080
```

### HTTPS Required

WebAuthn requires HTTPS (except for `localhost`). Ensure TLS is configured:

```bash
-e SENTINEL_TLS_AUTO=true
```

Or use a reverse proxy that terminates TLS.

### Passkey Registration Fails

- Ensure the browser supports WebAuthn (all modern browsers do)
- Check that the authenticator (hardware key, biometrics) is connected and functional
- Try a different browser to rule out browser-specific issues
- Check the browser console for detailed error messages

## Cookie Issues

### "Secure" Cookie Warning

If `SENTINEL_COOKIE_SECURE=true` (the default) but you are accessing Sentinel over plain HTTP, session cookies will not be set by the browser.

**Solutions:**

- Enable TLS: `-e SENTINEL_TLS_AUTO=true`
- Disable secure cookies for HTTP-only setups: `-e SENTINEL_COOKIE_SECURE=false`
- Use a reverse proxy that terminates TLS

## Logs and Debugging

### Enable Verbose Logging

JSON structured logging is enabled by default. For human-readable logs:

```bash
-e SENTINEL_LOG_JSON=false
```

### View Container Logs

```bash
# Follow logs in real time
docker logs -f docker-sentinel

# Last 100 lines
docker logs --tail 100 docker-sentinel

# Since a specific time
docker logs --since 2h docker-sentinel
```

### Activity Log

The [activity log](History-and-Logs) in the web UI records all actions, including errors. Navigate to **Logs** in the header to view it.

## Container Won't Start

### Permission Denied on Docker Socket

Ensure the Docker socket mount is correct:

```bash
-v /var/run/docker.sock:/var/run/docker.sock:ro
```

The container user must have access to the socket. Check permissions:

```bash
ls -la /var/run/docker.sock
```

### Port Already in Use

Change the host port if `8080` is taken:

```bash
-p 9090:8080
```

### Database Locked

Only one Sentinel instance can use the database at a time. Check for other instances:

```bash
docker ps | grep sentinel
```

### Database Corruption

If Sentinel fails to start due to database corruption, you can reset:

```bash
docker stop docker-sentinel
docker volume rm sentinel-data
docker start docker-sentinel
```

**Warning:** this deletes all container history, snapshots, and settings. You will need to complete the setup wizard again.

## Performance

### Scan Takes Too Long

- Check the number of containers Sentinel is monitoring (`sentinel_containers_monitored` metric)
- Registry checks are the main bottleneck. Add registry credentials for higher rate limits
- Use container name filters to exclude containers you don't want to monitor
- Increase the poll interval if frequent scans are not needed

### High Memory Usage

- Sentinel's memory usage scales with the number of containers and stored snapshots
- Old snapshots are automatically pruned, but you can check database size: `docker exec docker-sentinel ls -la /data/sentinel.db`
- Consider reducing the number of snapshots retained if memory is a concern

## See Also

- [Getting Started](Getting-Started) -- installation and first run
- [Configuration](Configuration) -- all environment variables
- [Authentication](Authentication) -- TLS and WebAuthn setup
- [REST API](REST-API) -- programmatic access and debugging
