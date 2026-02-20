# Cluster Mode

Cluster mode lets a single Sentinel **server** manage containers across multiple Docker hosts via lightweight **agents**. Communication uses gRPC bidirectional streaming over mutual TLS (TLS 1.3 minimum), with protobuf-serialised messages.

---

## Architecture

```
┌─────────────────────────────────┐
│  Server (192.168.1.10)          │
│  - Web UI      :8080            │
│  - gRPC        :9443            │
│  - Certificate Authority        │
│  - Issues mTLS certs to agents  │
└────────────┬────────────────────┘
             │ gRPC / mTLS
     ┌───────┴────────┐
     ▼                ▼
Agent (host-a)    Agent (host-b)
:8080 (local)     :8080 (local)
Reports state,    Reports state,
executes cmds     executes cmds
```

| Component | Role |
| --- | --- |
| Server | Central dashboard, certificate authority, command dispatcher |
| Agent | Connects to server, reports container state, executes commands |
| Transport | gRPC (bidirectional streaming), protobuf |
| Security | Mutual TLS — server signs each agent's certificate |

### gRPC Services

Defined in `internal/cluster/proto/sentinel.proto`.

| Service | RPC | Description |
| --- | --- | --- |
| `EnrollmentService` | `Enroll` (unary) | Agent presents token + CSR; receives signed cert |
| `AgentService` | `Channel` (bidi-stream) | Persistent command/event channel |
| `AgentService` | `ReportState` (unary) | Periodic container state push |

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
| --- | --- |
| 8080 | Web UI |
| 9443 | gRPC cluster endpoint |

On first run, navigate to `http://server:8080/setup`, select **Server** role, and tick **Enable cluster mode**.

---

## Agent Setup

### Method 1 — Setup Wizard

```bash
docker run -d \
  --name sentinel-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-agent-data:/data \
  -p 8080:8080 \
  ghcr.io/will-luck/docker-sentinel:latest
```

Navigate to `http://agent:8080/setup`:

1. Select **Agent** role.

   ![Agent role selection](images/07-setup-agent-selected.png)

2. Create a local admin account.
3. Enter the server address and enrollment token; click **Test Connection**.

   ![Agent connection](images/10-setup-agent-connection-filled.png)

4. Complete the wizard.

   ![Agent dashboard](images/12-agent-dashboard.png)

### Method 2 — Pre-Configured (Headless)

Set `SENTINEL_ENROLL_TOKEN` and the agent auto-enrolls on startup — no wizard needed.

```bash
docker run -d \
  --name sentinel-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-agent-data:/data \
  -e SENTINEL_MODE=agent \
  -e SENTINEL_SERVER_ADDR=192.168.1.60:9443 \
  -e SENTINEL_ENROLL_TOKEN=<token-from-server> \
  -e SENTINEL_HOST_NAME=my-agent \
  ghcr.io/will-luck/docker-sentinel:latest
```

| Variable | Description |
| --- | --- |
| `SENTINEL_MODE` | Set to `agent` |
| `SENTINEL_SERVER_ADDR` | Server host:port including the gRPC port |
| `SENTINEL_ENROLL_TOKEN` | One-time token from the server Cluster page |
| `SENTINEL_HOST_NAME` | Display name for this host in the dashboard |

---

## Enrollment Flow

Tokens are generated from the server's **Cluster** page (`POST /api/cluster/enroll-token`). Each token is 32 random bytes; the server stores an HMAC-SHA256 and shows the plaintext once.

1. Server admin generates a one-time enrollment token.
2. Agent sends `Enroll` RPC with token + PKCS#10 CSR.
3. Server validates the token (consumed on use), signs the CSR, returns signed cert + CA cert.
4. Agent stores cert, key, and CA cert in `SENTINEL_CLUSTER_DIR` (default `/data/cluster`).
5. All subsequent communication is authenticated via mTLS — no further token exchange.

---

## Host Lifecycle

| State | Meaning |
| --- | --- |
| `active` | Agent connected and reporting normally |
| `draining` | Scheduling of updates stopped; existing connections finish |
| `decommissioned` | Removed from active rotation |

Actions available from the Cluster page:

| Action | Effect |
| --- | --- |
| **Drain** | Stops scheduling updates to this host |
| **Revoke** | Adds the agent's certificate to the CRL; agent cannot reconnect without re-enrolling |
| **Remove** | Deletes the host from the registry |

---

## Agent Behaviour

| Parameter | Default | Description |
| --- | --- | --- |
| Heartbeat interval | 30 s | Frequency of `ReportState` calls |
| Reconnect backoff | 1 → 2 → 4 → 8 → 16 → 30 s | Exponential, capped at 30 s |
| `SENTINEL_GRACE_PERIOD_OFFLINE` | 30 min | Time offline before autonomous mode activates |
| `SENTINEL_CLUSTER_DIR` | `/data/cluster` | Certificate storage path |

### Autonomous Mode

If the agent loses connectivity for longer than `SENTINEL_GRACE_PERIOD_OFFLINE`, it enters **autonomous mode**:

- Monitors containers locally using its own policy copy.
- Applies auto-policy updates independently.
- Journals all actions for replay once the connection to the server is restored.

### Commands Handled by Agent

| Command | Description |
| --- | --- |
| `list-containers` | Return current container inventory |
| `update-container` | Pull new image and recreate container |
| `container-action` | Stop, start, or restart a container |
| `pull-image` | Pull without recreating |
| `run-hook` | Execute a lifecycle hook |
| `policy-sync` | Apply updated update-policy settings |
| `settings-sync` | Apply updated global settings |
| `cert-renewal-response` | Receive a freshly signed cert from the server |

### Certificate Renewal

The agent monitors its certificate expiry and requests renewal proactively by sending a new CSR to the server. The server signs it and returns the response via `cert-renewal-response`. No manual intervention is required.

### Deduplication

A 1000-entry LRU cache with a 5-minute TTL prevents duplicate command execution when the agent reconnects and replays its action journal.

---

## Dashboard Integration

Cluster containers appear as additional host groups on the main dashboard, organised into per-host accordion tabs.

![Cluster page](images/cluster-two-hosts.png)
