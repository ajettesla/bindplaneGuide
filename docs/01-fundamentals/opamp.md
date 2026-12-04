# Chapter 4: OpAMP (Open Agent Management Protocol)

## 4.1 Introduction

OpAMP is the OpenTelemetry standard protocol for managing collector agents. It defines how a management server communicates with collectors for configuration delivery, health monitoring, package management, and status reporting.

**Key Principle:** The collector **initiates** the connection to the server. The server does not need inbound access to collector networks.

## 4.2 Why OpAMP Exists

### The Problem: Collector Management at Scale

Before OpAMP, collector management was ad-hoc:
- SSH to each host to edit YAML
- No standard for remote configuration
- No health reporting protocol
- No upgrade mechanism
- Vendor-specific solutions (Datadog Agent, Splunk Forwarder, etc.)

### The OpAMP Solution

```
┌─────────────────────────────────────────────────────────────────────┐
│                    OPAMP ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BINDPLANE SERVER                          COLLECTOR               │
│  ┌─────────────────────┐                 ┌─────────────────┐       │
│  │ OpAMP Endpoint      │                 │ OpAMP Client    │       │
│  │ (WebSocket Server)  │◄─── WSS ───────▶│ (WebSocket)     │       │
│  └──────────┬──────────┘                 └────────┬────────┘       │
│             │                                     │                │
│             ▼                                     ▼                │
│  ┌─────────────────────┐                 ┌─────────────────┐       │
│  │ Management Logic    │                 │ Agent Logic     │       │
│  │ • Config storage    │                 │ • Pipeline exec │       │
│  │ • Fleet matching    │                 │ • Health report │       │
│  │ • Rollout engine    │                 │ • Upgrade apply │       │
│  │ • Package registry  │                 │ • Config apply  │       │
│  └─────────────────────┘                 └─────────────────┘       │
│                                                                     │
│  Collector INITIATES connection                                    │
│  Server does NOT need access to collector network                  │
│  Works through NAT, firewalls, load balancers                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 4.3 OpAMP Protocol Basics

### 4.3.1 Transport

| Property | Value |
|----------|-------|
| **Protocol** | WebSocket (WSS over TLS) |
| **Endpoint** | `/opamp` on server port (default 3001) |
| **Initiator** | Collector (client) |
| **TLS** | Required (WSS) |
| **Authentication** | Secret key in headers |

### 4.3.2 Connection Flow

```
COLLECTOR                                        SERVER
  │                                                │
  ├────────── WebSocket Upgrade ─────────────────▶│
  │                                                │
  │◀────────── 101 Switching Protocols ───────────┤
  │                                                │
  ├────────── AgentIdentification ───────────────▶│
  │  {                                              │
  │    "instance_uid": "collector-abc123",         │
  │    "capabilities": {...},                      │
  │    "identifying_attributes": {...}             │
  │  }                                              │
  │                                                │
  │◀────────── ServerToAgentCapabilities ─────────┤
  │  {                                              │
  │    "capabilities": {                            │
  │      "reports_effective_config": true,         │
  │      "accepts_config": true,                   │
  │      "accepts_package": true                   │
  │    }                                            │
  │  }                                              │
  │                                                │
  │◀────────── EffectiveConfig (config offer) ─────┤
  │  {                                              │
  │    "config_map": {                             │
  │      "yaml": "receivers: ..."                  │
  │    },                                          │
  │    "hash": "sha256:abc123..."                  │
  │  }                                              │
  │                                                │
  ├────────── EffectiveConfigReport ─────────────▶│
  │  {                                              │
  │    "status": "success",                        │
  │    "hash": "sha256:abc123..."                  │
  │  }                                              │
  │                                                │
  ├────────── AgentHealth (heartbeat) ───────────▶│  ◀── Every 30s
  │  {                                              │
  │    "status": "healthy",                        │
  │    "agent_description": {...}                  │
  │  }                                              │
  │                                                │
  │◀────────── PackageOffer (upgrade) ────────────┤  ◀── When upgrade initiated
  │  {                                              │
  │    "packages": [{                               │
  │      "name": "observiq-otel-collector",        │
  │      "version": "1.113.1",                     │
  │      "download_url": "https://.../artifact"    │
  │    }]                                          │
  │  }                                              │
  │                                                │
  ├────────── PackageStatus ─────────────────────▶│
  │  {                                              │
  │    "status": "downloading" → "installing" → "success"│
  │  }                                              │
  │                                                │
```

## 4.4 Message Types

### 4.4.1 Server → Collector

| Message | Purpose | When Sent |
|---------|---------|-----------|
| `ServerToAgentCapabilities` | Advertise server capabilities | After connection |
| `EffectiveConfig` | Deliver configuration | On rollout, reconnection, config change |
| `PackageOffer` | Offer binary upgrade | When admin triggers upgrade |
| `ConnectionSettings` | Heartbeat interval, TTL | After connection |
| `AgentDisconnect` | Graceful disconnect | Server shutdown, rebalance |

### 4.4.2 Collector → Server

| Message | Purpose | When Sent |
|---------|---------|-----------|
| `AgentIdentification` | Register with instance UID | Connection start |
| `EffectiveConfigReport` | Acknowledge config apply | After applying config |
| `AgentHealth` | Heartbeat + status | Every heartbeat interval (30s) |
| `PackageStatus` | Upgrade progress | During upgrade |
| `AgentDisconnect` | Graceful shutdown | Collector stop |

## 4.5 Key Capabilities

### 4.5.1 Configuration Delivery

```
CONFIGURATION DELIVERY FLOW
───────────────────────────
1. Admin creates/updates config in Bindplane UI/CLI
2. Config saved as draft revision in PostgreSQL
3. Admin starts rollout for config + fleet
4. Server computes target collectors (label match)
5. Server sends EffectiveConfig via OpAMP to each target
6. Collector receives config, validates, applies
7. Collector restarts affected pipelines
8. Collector sends EffectiveConfigReport (success/failed)
9. Server updates rollout status
```

### 4.5.2 Health Monitoring (Heartbeats)

```
HEARTBEAT BEHAVIOR (v1.105 defaults)
────────────────────────────────────
Heartbeat Interval:     30s    (--agents-heartbeat-interval)
Heartbeat TTL:          1m     (--agents-heartbeat-ttl)
Expiry Check Interval:  30s    (--agents-heartbeat-expiry-interval)

Collector State Machine:
  connected ──(no heartbeat 1m)──▶ expired ──(reap)──▶ disconnected
       │
       └──(heartbeat received)──▶ connected (reset timer)
```

**Collector States in UI:**
- `connected` - Recent heartbeat received
- `configuring` - Received config, applying
- `configured` - Config applied successfully
- `failed` - Config apply failed
- `disconnected` - No heartbeat > TTL

### 4.5.3 Package Management (Upgrades)

```
UPGRADE FLOW
────────────
1. Admin runs: bindplane update agent <id> --version v1.113.1
2. Server creates PackageOffer for target collector
3. Collector receives PackageOffer with download URL
4. Collector downloads artifact from package hosting endpoint
5. Collector validates artifact (checksum, signature)
6. Collector installs new binary (stops old, starts new)
6. Collector sends PackageStatus updates (downloading/installing/success)
7. Collector restarts with new version
8. Collector reconnects OpAMP, reports new version
```

## 4.6 Authentication

### 4.6.1 Collector Secret Key

```
COLLECTOR AUTHENTICATION
────────────────────────
Method: Secret Key (default)
Header: X-Bindplane-Authorization: <secret-key>
        OR Authorization: Bearer <secret-key>

Configuration (server):
  agents.auth-type: "secretKey"
  agents.auth-secret-key-headers: ["X-Bindplane-Authorization", "Authorization"]

Collector config (manager.yaml):
  server:
    endpoint: "wss://bindplane.example.com/opamp"
  credentials:
    type: "secret_key"
    secret_key: "sk-abc123..."
```

### 4.6.2 OAuth (Alternative)

```
Method: OAuth
Header: Authorization: Bearer <access-token>

Configuration (server):
  agents.auth-type: "secretKey,oauth"
```

## 4.7 Reconnection & Resilience

### 4.7.1 Connection Retry

```
RECONNECTION BEHAVIOR
─────────────────────
1. Collector starts, connects to server
2. If connection fails: exponential backoff (1s, 2s, 4s, 8s... max 60s)
3. If connected, then drops: immediate reconnect attempt
4. On reconnect: full AgentIdentification + capabilities exchange
5. Server sends current EffectiveConfig (may be same or new)
6. Collector applies if hash differs
```

### 4.7.2 Server Failure Impact

| Scenario | Collector Behavior | Data Plane |
|----------|-------------------|------------|
| Server restart (< 1m) | Reconnects, gets config, continues | **Unaffected** - pipelines keep running |
| Server down > 1m | Shows "disconnected" in UI | **Unaffected** - last config active |
| Server HA failover | Reconnects to new server via LB | **Unaffected** |
| Network partition | Queues data locally (if persistent queue) | **May buffer** - depends on queue config |

### 4.7.3 Configuration Persistence

- Collector **caches effective config locally** (file or memory)
- On restart without server: uses cached config
- Persistent queue survives restarts (if configured)
- File tail offsets stored in `storage` extension

## 4.8 OpAMP Gateway (Management Relay)

### 4.8.1 Purpose

```
OPAMP GATEWAY DEPLOYMENT
────────────────────────

INTERNET/DMZ                    INTERNAL NETWORK
─────────────                   ───────────────
┌─────────────┐                 ┌─────────────┐
│  Edge       │                 │ Bindplane   │
│  Collector  │── WSS ─────────▶│ OpAMP       │
│             │                 │ Gateway     │
└─────────────┘                 └──────┬──────┘
                                       │
                                       ▼
                              ┌─────────────┐
                              │ Bindplane   │
                              │ Server      │
                              └─────────────┘
```

### 4.8.2 Configuration

**Edge Collector (manager.yaml):**
```yaml
server:
  endpoint: "wss://opamp-gateway.dmz.example.com/opamp"
credentials:
  type: "secret_key"
  secret_key: "sk-edge-collector..."
```

**OpAMP Gateway Collector:**
```yaml
extensions:
  opamp_gateway:
    server:
      endpoint: "wss://bindplane.internal:3001/opamp"
    client:
      listen: "0.0.0.0:4320"
```

### 4.8.3 Gateway vs Server Distinction

| Feature | OpAMP Gateway | Bindplane Server |
|---------|---------------|------------------|
| Purpose | Relay OpAMP traffic | Full management |
| Config delivery | Pass-through | Originates config |
| Package hosting | No | Yes |
| RBAC | No | Yes |
| Collector enrollment | No | Yes |
| Deployment | DMZ edge | Internal trusted |

## 4.9 Verification

**Verification: SPEC**  
**Source:** [OpenTelemetry OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)  
**Version:** 1.0.0

**Verification: DOCS**  
**Source:** [Bindplane OpAMP Documentation](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)  
**Version:** v1.105.0

**Verification: LAB**  
**Tested:** Collector registration, config delivery, heartbeat, upgrade  
**Environment:** v1.105.1 server + v1.113.1 collector  
**Date:** 2026-12-03

## 4.10 References

- [OpenTelemetry OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)
- [Bindplane OpAMP Documentation](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- [OpAMP Connection Retries](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-retries)
- [OpAMP Connection States](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-states)
- [OpAMP Heartbeats](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/heartbeats)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)