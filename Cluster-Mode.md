# Cluster Mode

Cluster mode lets a single Sentinel **server** manage containers across multiple Docker hosts via lightweight **agents**. Communication uses gRPC bidirectional streaming over mutual TLS (TLS 1.3 minimum), with protobuf-serialised messages.

![Cluster](images/cluster.png)

---

## Architecture

```text
                    ┌──────────────────────────────┐
                    │  Server                       │
                    │  - Web UI          :8080      │
                    │  - gRPC            :9443      │
                    │  - Certificate Authority      │
                    │  - Host registry (BoltDB)     │
                    └──────┬───────────┬────────────┘
                           │           │
                    gRPC/mTLS    gRPC/mTLS
                           │           │
              ┌────────────┘           └────────────┐
              ▼                                     ▼
     ┌─────────────────┐               ┌─────────────────┐
     │  Agent (host-a)  │               │  Agent (host-b)  │
     │  Reports state   │               │  Reports state   │
     │  Executes cmds   │               │  Executes cmds   │
     └─────────────────┘               └─────────────────┘
```

| Component | Role |
|-----------|------|
| Server | Central dashboard, certificate authority, command dispatcher, host registry |
| Agent | Connects to server, reports container state, executes commands locally |
| Transport | gRPC with protobuf serialisation, bidirectional streaming |
| Security | Mutual TLS with built-in CA. Server signs each agent's certificate. |

### gRPC Services

Defined in `internal/cluster/proto/sentinel.proto`.

| Service | RPC | Type | Description |
|---------|-----|------|-------------|
| `EnrollmentService` | `Enroll` | Unary | Agent presents token + CSR, receives signed cert |
| `AgentService` | `Channel` | Bidi-stream | Persistent command/event channel |
| `AgentService` | `ReportState` | Unary | Full container state snapshot |

### Message Types

**Server to Agent:**

| Message | Purpose |
|---------|---------|
| `ListContainersRequest` | Request a fresh container list |
| `UpdateContainerRequest` | Trigger a container update (pull, stop, recreate, start) |
| `ContainerActionRequest` | Stop, start, or restart a container |
| `FetchLogsRequest` | Retrieve container logs |
| `PullImageRequest` | Pre-pull an image |
| `RunHookRequest` | Execute a command inside a container |
| `PolicySync` | Push policy updates to the agent cache |
| `SettingsSync` | Push operational settings to the agent cache |
| `CertRenewalResponse` | Deliver a renewed certificate |

**Agent to Server:**

| Message | Purpose |
|---------|---------|
| `Heartbeat` | Periodic keepalive with version and feature flags |
| `ContainerList` | Container state snapshot |
| `UpdateResult` | Outcome of an update operation |
| `ContainerActionResult` | Outcome of a stop/start/restart |
| `FetchLogsResult` | Container log output |
| `HookResult` | Hook execution result with exit code |
| `RollbackResult` | Outcome of a rollback |
| `OfflineJournal` | Batch replay of actions taken while disconnected |
| `CertRenewalCSR` | Certificate renewal request |

---

## Server Setup

```bash
docker run -d \
  --name sentinel-server \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-data:/data \
  -p 8080:8080 \
  -p 9443:9443 \
  -e SENTINEL_CLUSTER=true \
  ghcr.io/will-luck/docker-sentinel:latest
```

| Port | Purpose |
|------|---------|
| 8080 | Web UI and REST API |
| 9443 | gRPC cluster endpoint (mTLS) |

Alternatively, run without `SENTINEL_CLUSTER=true` and select **Server** role with cluster mode enabled during the setup wizard at `http://server:8080/setup`.

On first start, the server:

1. Creates a self-signed CA in `SENTINEL_CLUSTER_DIR` (default `/data/cluster`).
2. Generates an HMAC signing key for enrollment tokens.
3. Issues an ephemeral server certificate from the CA.
4. Starts the gRPC listener on `SENTINEL_CLUSTER_PORT`.

---

## Agent Enrollment

### Method 1: Setup Wizard

1. On the server, go to the **Cluster** page and click **Generate Enrollment Token**. Tokens are single-use and expire after the configured duration.
2. Start a plain Sentinel container on the agent host:

```bash
docker run -d \
  --name sentinel-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-agent-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

3. Navigate to `http://agent:8080/setup`, select **Agent** role, enter the server address and enrollment token, and complete the wizard.

### Method 2: Pre-Configured (Headless)

Set `SENTINEL_ENROLL_TOKEN` and the agent auto-enrolls on startup with no wizard needed.

```bash
docker run -d \
  --name sentinel-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-agent-data:/data \
  -e SENTINEL_MODE=agent \
  -e SENTINEL_SERVER_ADDR=10.0.0.10:9443 \
  -e SENTINEL_ENROLL_TOKEN=<token> \
  -e SENTINEL_HOST_NAME=worker-1 \
  ghcr.io/will-luck/docker-sentinel:latest
```

### Enrollment Flow (Internal)

1. Server admin generates a one-time token (`POST /api/cluster/enroll-token`). Only the HMAC-SHA256 hash is stored; the plaintext is shown once. The token ends with the fingerprint of the server's CA (`<secret>.<fingerprint>`), so copy all of it.
2. Agent generates an ECDSA P-256 key pair and creates a PKCS#10 CSR.
3. Agent connects to the server **without** a client certificate. The server sends its CA in the TLS handshake, and the agent checks that its fingerprint matches the one in the token before it sends the token, and again on the CA it receives. A token without a fingerprint (from an older server) still enrols, with a warning that the server could not be checked.
4. Agent sends `Enroll` RPC with the token and CSR.
5. Server validates the token (HMAC comparison), marks it used, signs the CSR.
6. Server returns: host ID, CA certificate PEM, signed agent certificate PEM.
7. Agent persists `ca.pem`, `agent.pem`, `agent-key.pem`, and `host-id` to `SENTINEL_CLUSTER_DIR`.
8. All subsequent connections use mTLS with the enrolled certificate.

If the answer never reaches the agent, the same agent (the same key) may enrol again with the same token for 10 minutes and gets the same host. Every refused token (used, expired, not matching) is logged with the host name and address that presented it.

---

## mTLS Security

| Property | Detail |
|----------|--------|
| CA algorithm | ECDSA P-256 |
| CA validity | 10 years |
| Certificate validity | 1 year (server and agent) |
| Minimum TLS version | 1.3 |
| Server cert key usage | ServerAuth + ClientAuth |
| Agent cert key usage | ClientAuth only |
| Server SAN | localhost, 127.0.0.1, ::1, plus all private IPs from host interfaces, plus any entries from `SENTINEL_CLUSTER_ADVERTISE` |
| Token signing | HMAC-SHA256 with a random 32-byte key (persisted to `hmac-key.bin`) |
| Revocation | Certificate serial added to BoltDB CRL; checked at TLS handshake and per-RPC |
| Certificate renewal | Agent sends a new CSR in the last third of its certificate's life; server signs and delivers it inline (see [Certificate Renewal](#certificate-renewal)) |
| Clock skew | Certificates are valid from 24 hours before they are issued |

### Certificate Renewal

An agent certificate lasts a year. Once less than a third of its life is left, the agent asks the server for a new one over its live connection and switches to it. The server keeps the old certificate valid until the agent connects with the new one. The server also renews its own certificate before it expires.

- Agents ask only a server that says it renews safely. A v3.0.0 agent keeps its working certificate (and logs a warning) when its server is older, so **upgrade the server before the agents**.
- Agents older than v3.0.0 do not renew. Update them before their first year is up; with **Auto-update agents** on, the server does this for you.
- The server signs a renewal only for a new ECDSA P-256 or P-384 key, at most once per host every five minutes.
- Certificates are valid from 24 hours back, so an agent whose clock runs behind the server can still connect. An expired or not-yet-valid certificate gets its own explanation in the agent log, pointing at the clocks where that is the cause.

The enrollment token signing key is a dedicated random secret (not derived from the CA certificate). It is generated on first run and stored with 0600 permissions.

---

## Host Lifecycle

| State | Description |
|-------|-------------|
| Active | Agent connected. Containers visible on the dashboard. Commands dispatched normally. |
| Paused | No new updates dispatched from any path (a rollback still goes through). In-progress operations finish. Agent remains connected. Use **Resume** to end the pause. |
| Decommissioned | Certificate revoked. Agent cannot reconnect without re-enrolling. |

### Actions

| Action | API | Effect |
|--------|-----|--------|
| Pause | `POST /api/cluster/hosts/{id}/pause` | Stop scheduling updates on this host (a rollback still goes through) |
| Resume | `POST /api/cluster/hosts/{id}/resume` | End the pause |
| Remove | `DELETE /api/cluster/hosts/{id}` | Disconnect agent, delete from registry |
| Revoke | `POST /api/cluster/hosts/{id}/revoke` | Add cert serial to CRL, disconnect, delete from registry |

### Enrolling a New Agent

![Cluster Enrol](images/cluster-enroll.png)

Click **Generate Token** on the Cluster page to produce a one-time enrolment token, then run the displayed `docker run` command on the new host.

### Connectors

![Connectors NPM](images/connectors.png)

### SENTINEL_CLUSTER_ADVERTISE

By default, the server TLS certificate includes `localhost`, `127.0.0.1`, `::1`, and all private IPs detected on host network interfaces. If agents connect via an address that is not in this set (e.g. a Tailscale IP, a DNS name, or a public IP), TLS verification will fail because the server address does not match any certificate SAN.

Set `SENTINEL_CLUSTER_ADVERTISE` to a comma-separated list of additional IPs or hostnames that should be included in the server certificate:

```bash
-e SENTINEL_CLUSTER_ADVERTISE="100.64.0.5,sentinel.example.com"
```

The values are parsed at certificate generation time. IP addresses become IP SANs; hostnames become DNS SANs. If the server certificate already exists, changing this variable takes effect on the next certificate renewal or after deleting the existing certificate files from `SENTINEL_CLUSTER_DIR`.

This can also be configured at runtime via **Settings > Cluster** in the web UI (the `advertise_addr` field).

---

### Duplicate Engines

Each Docker daemon has a unique Engine ID, which each agent reports in its heartbeat. If the same Docker engine is enrolled as more than one host (for example an agent installed twice on one machine), its containers are counted twice and approvals can race.

From v3.0.0 the server logs a warning naming both hosts, and the Cluster page shows a warning on the host card. Sentinel does not remove either host: remove the duplicate yourself.

---

## Remote Container Management

From the server dashboard, operators can manage containers on any connected agent host:

| Operation | Description |
|-----------|-------------|
| List containers | Real-time container list with state, image, ports |
| Update | Pull new image, swap in a replacement container with the same config |
| Stop / Start / Restart | Container lifecycle actions |
| View logs | Fetch the last N lines of container output (max 500) |
| Run hooks | Execute lifecycle hooks around an update (see [Lifecycle Hooks on Agents](#lifecycle-hooks-on-agents)) |

All operations use synchronous request/response over the bidirectional gRPC stream. The server registers a response channel before sending a command and blocks until the agent replies or a timeout occurs.

### Update Flow (Remote)

1. Server sends `UpdateContainerRequest` with container name, target image, and optional digest.
2. Agent inspects the running container to capture its full configuration.
3. Agent pulls the target image, using the registry credentials the server sends with the request (stored logins and cloud registry logins for the image's registry).
4. Agent parks the old container as `<name>-sentinel-old`, creates the replacement under the real name with the new image's defaults (keeping the settings you made yourself, plus volumes, ports and networks), and starts it.
5. Once the new container has started, the agent removes the old one. On any failure it puts the old one back and starts it again.
6. Agent pushes a fresh container list followed by the `UpdateResult`.

Anonymous volumes (an image `VOLUME` or a bare `-v /path`) are carried over, as on the server. `sentinel.remove-volumes=true` on a container, or `SENTINEL_REMOVE_VOLUMES=true` on the agent, starts the updated container on fresh anonymous volumes instead (see [Settings Sync](#settings-sync) for the server's setting).

Before it asks an agent to update, the server checks the image signature with the same rules as for its own containers (see [Configuration Reference](Configuration-Reference#signature-verification)). A rollback is not checked.

### Remote Containers Follow the Same Rules

A scan applies the same rules to a container on an agent as to a local one: the update delay, the maintenance window, the `sentinel.schedule` label, pull-only (global or `sentinel.pull-only`; the agent pulls the image and reports how it went, and the container is left alone) and "Ignore version". A host that is paused gets no new updates from any path.

Notifications are sent when an update of a remote container is available, starts, succeeds or fails, named "container on host". Agents send their container list every 5 minutes, so a container stopped or started by hand shows its new state without waiting for the next scan. An agent restarted with a new `SENTINEL_HOST_NAME` takes the new name in the cluster.

### Lifecycle Hooks on Agents

[Lifecycle hooks](Lifecycle-Hooks) run around a remote update exactly as around a local one. The hooks saved on the server for that container win over its `sentinel.hook.*` labels. The pre-update hook runs in the old container before anything changes (exit 75 skips the update; any other failure aborts it) and the post-update hook runs in the new container (a failure is reported with the result). They follow the hooks setting, which the server sends to its agents. A rollback runs no hooks.

### Validation and Rollback on Agents

An agent validates a new container as the server does for its own: it waits the grace period (the server's, the agent's `SENTINEL_GRACE_PERIOD`, or the container's `sentinel.grace-period` label), then checks the container is still running and, with a healthcheck, healthy. Otherwise it puts the old container back and reports a rollback, with the reason (exit code, restart count or healthcheck output). The server notifies the failure and the rollback and applies its rollback policy to the container, as for a local rollback. A container on another host has a **Rollback** button on its page when the hub knows what it ran before its last update; the confirm names the host and the image it goes back to. Rollbacks are recorded in History as rollbacks and notified.

An agent's self-update is reported by the agent that comes back (the new version, or the old one put back); the server records one row and sends one notification, and records a failure after 10 minutes without an outcome.

### Crash Recovery

Agents run every update through the same journalled swap as the server does, with the journal kept in the agent's database (`SENTINEL_DB_PATH`). If an agent is killed part way through an update (restart, crash, host reboot), the update is finished or undone when the agent starts again, and retried every minute until it is resolved. Until then the agent refuses other updates of that container.

If an agent cannot resolve one on its own, fix the containers on that host by hand and then discard the record from the server:

```bash
curl -X DELETE -H "Authorization: Bearer $TOKEN" \
  "http://sentinel-hub:8080/api/swaps/nginx?host=<hostID>"
```

Agents older than v3.0.0 cannot do this, and the server says so.

A stopping agent waits up to 90 seconds for commands it is running (an update half way through) before it closes its database, and exits cleanly.

### Settings Sync

The server sends its image cleanup, image backup, lifecycle hooks and dependency awareness settings to each agent when it connects, and again within a heartbeat (30 seconds) of a change. Agents keep the last ones received for when the server is away. **A setting given in an agent's own environment** (`SENTINEL_IMAGE_CLEANUP`, `SENTINEL_IMAGE_BACKUP`, `SENTINEL_HOOKS`, `SENTINEL_DEPS`, `SENTINEL_REMOVE_VOLUMES`) **wins on that agent's host**; the cluster settings page says so. Update delay, rollback policy and the update policy itself stay with the server, which decides when a remote update runs.

Remove volumes is sent only when **Remove volumes on agents too** is on in the cluster settings (off by default). Check it before turning it on: an agent's containers then start on new anonymous volumes and the old ones are deleted.

After an update an agent removes the old image when image cleanup is on, tags it as a backup first when image backup is on, and restarts the container's dependents when dependency awareness is on.

---

## Autonomous Mode

If the agent loses connectivity for longer than `SENTINEL_GRACE_PERIOD_OFFLINE` (default `30m`), it enters autonomous mode:

- **Monitors** containers locally using its cached copy of the server's policies and settings.
- **Does not** attempt container updates (registry checks require the server).
- **Journals** all observed state changes to a JSON file on disk.
- **Reconnects** automatically when the server is reachable again, using exponential backoff (1s, 2s, 4s, ... capped at 30s).

On reconnection:

1. Agent sends its full state report.
2. Agent replays the offline journal to the server via the `OfflineJournal` message.
3. Agent clears the local journal.
4. Normal heartbeat/command loop resumes.

### Policy Cache

The agent caches policies and settings pushed by the server via `PolicySync` and `SettingsSync` messages. The cache is persisted to `policy_cache.json` in the agent's data directory so it survives agent restarts.

Policy resolution order (highest priority first):

1. Container labels (`sentinel.policy`)
2. Server-pushed per-container overrides
3. Server-pushed default policy
4. Hardcoded fallback: `manual`

---

## Agent Auto-Update

The server automatically updates agents running a different version. On each poll cycle, it compares its own version against the version reported in each agent's heartbeat. If they differ, the server:

1. Finds the container with `sentinel.self=true` label on the agent host.
2. Sends an `UpdateContainerRequest` with the server's version tag.
3. The agent pulls the new image, recreates its own container, and the new process reconnects.

Dev builds (version `dev` or empty) are skipped.

---

## Network Requirements

| Direction | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| Agent to Server | 9443 (configurable) | TCP/TLS 1.3 | gRPC cluster communication |
| Server to Agent | None | | Server does not initiate connections; agents connect outbound |

The gRPC connection is persistent (long-lived bidirectional stream). Agents reconnect automatically on any interruption. Firewalls must allow agents to reach the server on `SENTINEL_CLUSTER_PORT`.

---

## Cluster Settings in the Web UI

The Cluster page in the web UI provides:

- **Host list** with connection status, last seen time, agent version, and container counts.
- **Generate Enrollment Token** button for adding new agents.
- **Per-host actions**: pause, remove, revoke.
- **Host grouping** in the dashboard, with containers visually grouped by their host.
- **Connection status indicators**: connected (green), disconnected with timestamp and disconnect reason (network, cert, server).

---

## Supported Agent Features

Agents advertise their capabilities during heartbeat. Current feature set:

| Feature | Description |
|---------|-------------|
| `update` | Container update lifecycle (pull, stop, recreate, start) |
| `hooks` | Execute commands inside containers |
| `pull` | Pre-pull images |
| `list` | List containers |
| `logs` | Fetch container logs |

---

## Environment Variables

### Server

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_CLUSTER` | `false` | Enable the gRPC cluster listener |
| `SENTINEL_CLUSTER_PORT` | `9443` | gRPC listen port. When set in the environment it wins over the port saved in the settings |
| `SENTINEL_CLUSTER_DIR` | `/data/cluster` | CA, certificates, and HMAC key storage |
| `SENTINEL_CLUSTER_ADVERTISE` | (empty) | Extra IPs or hostnames added to the server TLS certificate as Subject Alternative Names (comma-separated) |

### Agent

| Variable | Default | Description |
|----------|---------|-------------|
| `SENTINEL_MODE` | (auto) | Set to `agent` for agent-only mode |
| `SENTINEL_SERVER_ADDR` | | Server `host:port` for gRPC connection |
| `SENTINEL_ENROLL_TOKEN` | | One-time enrollment token (consumed on first start) |
| `SENTINEL_HOST_NAME` | | Human-readable agent name displayed in the dashboard |
| `SENTINEL_GRACE_PERIOD_OFFLINE` | `30m` | Time offline before autonomous mode activates |
| `SENTINEL_CLUSTER_DIR` | `/data/cluster` | Local certificate and state storage |
| `SENTINEL_REMOVE_VOLUMES` | `false` | Start updated containers on fresh anonymous volumes. Wins over the server's setting on this agent |
| `SENTINEL_WEB_ENABLED` | `true` | Set `false` for a headless agent. With `SENTINEL_ENROLL_TOKEN` and `SENTINEL_SERVER_ADDR` set, the agent role is selected on a fresh start (an explicit `SENTINEL_MODE` still wins) |

---

## Troubleshooting

### Agent cannot connect

| Symptom | Cause | Fix |
|---------|-------|-----|
| `connection refused` | Server not listening or wrong port | Verify `SENTINEL_CLUSTER=true` on server; check `SENTINEL_CLUSTER_PORT` matches |
| `certificate has been revoked` | Agent cert was revoked via the UI | Re-enroll with a new token |
| `host not registered` | Agent's host ID not in server registry (data loss or manual deletion) | Re-enroll with a new token and fresh data volume |
| `transport is closing` / repeated reconnects | Network instability | Check firewalls, MTU, and connectivity between agent and server |
| `TLS handshake failure` | Clock skew or expired certificate | Verify system clocks are synchronised (NTP); check cert validity dates |

### Agent shows as disconnected

The server marks an agent as disconnected when its gRPC stream ends. Disconnect reasons are classified:

| Category | Meaning |
|----------|---------|
| `network` | Connection lost (EOF, timeout, reset, transport closed) |
| `cert` | Permission denied or host not registered (certificate issue) |
| `server` | Stream cancelled by server (e.g. host revoked or replaced) |

### Keepalive

Both ends send keepalive pings on a quiet connection and drop it after 40 seconds without an answer, so a network partition is noticed quickly. An agent pings that often only a server that says it accepts it; with an older server it pings every five minutes.

### Stale agent stream

If an agent reconnects while the server still has an old stream open (e.g. after a network partition), the server automatically cancels the old stream and registers the new one. A `"replaced stale stream"` log entry is emitted.

### Enrollment token issues

| Problem | Fix |
|---------|-----|
| Token expired | Generate a new token from the Cluster page |
| Token already used | Each token is single-use; generate a new one |
| Token too short | Tokens are 64 hex characters; verify the full token was copied |

### CA certificate mismatch

If the server's CA was regenerated (e.g. the cluster data volume was deleted, or the server was migrated to a new host), agents that still have the old CA certificate cached locally will fail to connect. The agent logs this once:

```
server CA mismatch -- the server's TLS certificate has changed since this agent enrolled
```

The log entry includes a `fix` field with the resolution steps, and a `data_dir` field showing where the agent stores its certificate data.

**Resolution:**

1. Stop the agent container.
2. Delete the agent's cluster data directory (default: `/data/cluster` inside the container, or the path set by `SENTINEL_CLUSTER_DIR`).
3. Generate a new enrolment token on the server via the Cluster page.
4. Restart the agent with `SENTINEL_ENROLL_TOKEN` set to the new token.

The agent will re-enrol with the server's new CA and receive a fresh certificate. This message is logged once per agent lifecycle to avoid log spam.

### Agent version mismatch

If the server and agent are running different versions, the server automatically triggers an update. Check server logs for `"agent version mismatch"` entries. The agent container must have the `sentinel.self=true` label for auto-update to locate it.
