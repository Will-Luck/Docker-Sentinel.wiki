# Cluster Mode

Cluster mode lets a single Sentinel **server** manage containers across multiple Docker hosts via lightweight **agents**. Communication uses gRPC bidirectional streaming over mutual TLS (TLS 1.3 minimum), with protobuf-serialised messages.

![Cluster](images/10-cluster.png)

---

## Architecture

```text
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

| Component | Role                                                         |
|-----------|--------------------------------------------------------------|
| Server    | Central dashboard, certificate authority, command dispatcher |
| Agent     | Connects to server, reports container state, executes cmds   |
| Transport | gRPC (bidirectional streaming), protobuf                     |
| Security  | Mutual TLS - server signs each agent certificate             |

### gRPC Services

Defined in `internal/cluster/proto/sentinel.proto`.

| Service             | RPC           | Description                                              |
|---------------------|---------------|----------------------------------------------------------|
| `EnrollmentService` | `Enroll`      | Unary - agent presents token + CSR; receives signed cert |
| `AgentService`      | `Channel`     | Bidi-stream - persistent command/event channel           |
| `AgentService`      | `ReportState` | Unary - periodic container state push                    |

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

| Port | Purpose               |
|------|-----------------------|
| 8080 | Web UI                |
| 9443 | gRPC cluster endpoint |

Alternatively, run without `SENTINEL_CLUSTER=true` and select **Server** role with cluster mode enabled during the setup wizard at `http://server:8080/setup`.

---

## Agent Enrollment

### Method 1 — Setup Wizard

1. On the server, go to **Cluster** page and click **Generate Enrollment Token**. Tokens are single-use.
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

3. Navigate to `http://agent:8080/setup`, select **Agent** role, enter the server address and token, and complete the wizard.

### Method 2 — Pre-Configured (Headless)

Set `SENTINEL_ENROLL_TOKEN` and the agent auto-enrolls on startup — no wizard needed.

```bash
docker run -d \
  --name sentinel-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v sentinel-agent-data:/data \
  -e SENTINEL_MODE=agent \
  -e SENTINEL_SERVER_ADDR=server-ip:9443 \
  -e SENTINEL_ENROLL_TOKEN=<token> \
  -e SENTINEL_HOST_NAME=my-agent \
  ghcr.io/will-luck/docker-sentinel:latest
```

---

## Enrollment Flow

1. Server admin generates a one-time enrollment token (`POST /api/cluster/enroll-token`).
2. Agent sends `Enroll` RPC with token + PKCS#10 CSR.
3. Server validates the token (consumed on use), signs the CSR, returns signed cert + CA cert.
4. Agent stores cert, key, and CA cert in `SENTINEL_CLUSTER_DIR` (default `/data/cluster`).
5. All subsequent communication is authenticated via mTLS — no further token exchange.

---

## mTLS Security

| Property              | Detail                                                    |
|-----------------------|-----------------------------------------------------------|
| Minimum TLS version   | 1.3                                                       |
| Certificate authority | Server acts as its own CA                                 |
| CSR format            | PKCS#10                                                   |
| Certificate storage   | `/data/cluster` on each agent                             |
| Revocation            | Revoked certificates added to CRL; agent cannot reconnect |
| Renewal               | Agent monitors expiry and sends a new CSR proactively     |

---

## Host Lifecycle

| Action  | Effect                                                              |
|---------|---------------------------------------------------------------------|
| Online  | Agent connected - containers visible on server dashboard            |
| Offline | Agent disconnected - shown as offline, no commands dispatched       |
| Drain   | Stop scheduling updates on this host; existing operations finish    |
| Revoke  | Add agent cert to CRL - agent cannot reconnect without re-enrolling |
| Remove  | Delete host from cluster registry entirely                          |

---

## Autonomous Mode

If the agent loses connectivity for longer than `SENTINEL_GRACE_PERIOD_OFFLINE` (default `30m`), it enters **autonomous mode**:

- Monitors containers locally using its own copy of the policy.
- Applies auto-policy updates independently.
- Journals all actions for replay once the server connection is restored.
- Reconnects automatically when the server is reachable again.

---

## Environment Variables

| Variable                        | Default         | Description                                   |
|---------------------------------|-----------------|-----------------------------------------------|
| `SENTINEL_CLUSTER`              | `false`         | Enable cluster mode (server)                  |
| `SENTINEL_CLUSTER_PORT`         | `9443`          | gRPC listen port                              |
| `SENTINEL_CLUSTER_DIR`          | `/data/cluster` | Certificate and state storage path            |
| `SENTINEL_MODE`                 | (auto)          | `server` or `agent`                           |
| `SENTINEL_SERVER_ADDR`          | -               | Server `host:port` for agents                 |
| `SENTINEL_ENROLL_TOKEN`         | -               | One-time enrollment token                     |
| `SENTINEL_HOST_NAME`            | -               | Agent display name in the dashboard           |
| `SENTINEL_GRACE_PERIOD_OFFLINE` | `30m`           | Time offline before autonomous mode activates |
