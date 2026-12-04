# Chapter 7: Event Bus

## 7.1 Introduction

The Event Bus is Bindplane's internal messaging system for cross-server coordination in high-availability deployments. It enables multiple Bindplane Server instances to stay synchronized without direct coupling.

## 7.2 Why PostgreSQL Alone Is Insufficient

### The Two-Server Problem

```
SCENARIO: Two Bindplane Servers (A, B) behind a Load Balancer
────────────────────────────────────────────────────────────────────

1. Admin connects to Server A (via LB)
2. Admin saves configuration change
3. Server A writes to PostgreSQL ✓
4. Collector is connected to Server B via OpAMP
5. PostgreSQL write alone does NOT notify Server B
6. Server B never knows about the change
7. Collector on Server B never receives new config

RESULT: Configuration drift between servers
```

### Solution: Event Bus

```
WITH EVENT BUS
──────────────

1. Admin connects to Server A
2. Admin saves configuration change
3. Server A writes to PostgreSQL ✓
4. Server A publishes "configuration.changed" event to Event Bus
5. Event Bus delivers event to Server B (subscriber)
6. Server B receives event, fetches new config from PostgreSQL
7. Server B pushes EffectiveConfig to its connected collectors via OpAMP
8. Collector receives new config

RESULT: Both servers synchronized
```

## 7.3 Event Bus Types

Bindplane supports three Event Bus implementations:

| Type | Description | Use Case |
|------|-------------|----------|
| **Local** | In-process channel | Single server (standalone) |
| **NATS** | Distributed messaging | Self-hosted HA (VMs, K8s) |
| **Google Pub/Sub** | Managed cloud messaging | Cloud HA with Google connectivity |

## 7.4 Local Event Bus

### 7.4.1 Architecture

```
LOCAL EVENT BUS (Single Server)
─────────────────────────────────

┌─────────────────────────────────────────────────────────────┐
│                    BINDPLANE SERVER                          │
│                                                              │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐    │
│  │ Management  │     │  Event Bus  │     │  OpAMP      │    │
│  │ Components  │────▶│  (In-Proc)  │◀───▶│  Manager    │    │
│  └─────────────┘     └─────────────┘     └─────────────┘    │
│        │                    ▲                    │            │
│        │         Internal  │         OpAMP      │            │
│        │         Channel   │         Messages   │            │
│        ▼                    │                    ▼            │
│  ┌─────────────────────────────────────────────────────┐     │
│  │                   POSTGRESQL                         │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                              │
│  No cross-server coordination needed                         │
│  Simplest deployment                                         │
└─────────────────────────────────────────────────────────────┘
```

### 7.4.2 Configuration

```yaml
eventBus:
  type: local
```

No additional configuration required. Default for standalone.

### 7.4.3 Limitations

- **No HA support** - Only works with single server
- **No cross-process communication** - In-process only
- **Events lost on restart** - No persistence

## 7.5 NATS Event Bus

### 7.5.1 Architecture

```
NATS EVENT BUS (HA Deployment)
───────────────────────────────

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Bindplane   │    │ Bindplane   │    │ Bindplane   │
│ Server 1    │    │ Server 2    │    │ Server 3    │
│             │    │             │    │             │
│ ┌─────────┐ │    │ ┌─────────┐ │    │ ┌─────────┐ │
│ │NATS Client│    │ │NATS Client│    │ │NATS Client│ │
│ └────┬────┘ │    │ └────┬────┘ │    │ └────┬────┘ │
└───────┼──────┘    └───────┼──────┘    └───────┼──────┘
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────┐
│                    NATS CLUSTER                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ NATS 1   │◄─▶│ NATS 2   │◄─▶│ NATS 3   │               │
│  │ (Cluster)│   │ (Cluster)│   │ (Cluster)│               │
│  └──────────┘  └──────────┘  └──────────┘               │
│         ▲                  ▲                  ▲          │
│         │                  │                  │          │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐    │
│  │ Client:4222 │  │ Client:4222 │  │ Client:4222 │    │
│  │ Cluster:6222│  │ Cluster:6222│  │ Cluster:6222│    │
│  │ HTTP:8222   │  │ HTTP:8222   │  │ HTTP:8222   │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────┘
```

### 7.5.2 NATS Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 4222 | NATS | Client connections (collectors, servers) |
| 6222 | NATS | Cluster routes (server-to-server) |
| 8222 | HTTP | Monitoring/management endpoint |

### 7.5.3 Configuration (VM Deployment)

**Server 1 (bindplane.yaml):**
```yaml
eventBus:
  type: nats
  nats:
    client:
      endpoint: "nats://localhost:4222"
      subject: "bindplane-event-bus"
    server:
      enable: true
      client:
        host: "0.0.0.0"
        port: 4222
      http:
        host: "0.0.0.0"
        port: 8222
      cluster:
        name: "bindplane"
        host: "0.0.0.0"
        port: 6222
        routes:
          - "nats://bp-2.internal:6222"
          - "nats://bp-3.internal:6222"
    tls:
      ca: ["/etc/bindplane/nats-ca.crt"]
      cert: "/etc/bindplane/nats-server.crt"
      key: "/etc/bindplane/nats-server.key"
```

**Server 2 (bindplane.yaml):**
```yaml
eventBus:
  type: nats
  nats:
    client:
      endpoint: "nats://localhost:4222"
      subject: "bindplane-event-bus"
    server:
      enable: true
      cluster:
        routes:
          - "nats://bp-1.internal:6222"
          - "nats://bp-3.internal:6222"
    tls:
      ca: ["/etc/bindplane/nats-ca.crt"]
      cert: "/etc/bindplane/nats-server.crt"
      key: "/etc/bindplane/nats-server.key"
```

### 7.5.4 Kubernetes (Helm)

```yaml
# values.yaml
eventbus:
  type: nats
  nats:
    # Chart deploys 3 StatefulSet pods automatically
    # Each pod runs embedded NATS server
    # Cluster forms via headless service
```

### 7.5.5 TLS for NATS

```yaml
nats:
  tls:
    ca: ["/etc/bindplane/nats-ca.crt"]
    cert: "/etc/bindplane/nats-server.crt"
    key: "/etc/bindplane/nats-server.key"
  server:
    # TLS config for server-to-server
  client:
    # TLS config for client connections
```

### 7.5.6 NATS vs JetStream

| Feature | Core NATS | JetStream |
|---------|-----------|-----------|
| Persistence | No | Yes |
| Acknowledgment | No | Yes |
| Replay | No | Yes |
| Bindplane Usage | **Yes (Event Bus)** | No (not used) |

**Bindplane uses core NATS only** - Events are fire-and-forget, no persistence needed.

### 7.5.7 NATS Cluster Formation

```
CLUSTER FORMATION
─────────────────

1. Each NATS server starts with --cluster configuration
2. Servers connect to routes (other cluster members)
3. Cluster forms when majority reachable (quorum)
4. Route connections exchange cluster topology
5. Clients connect to any node, get cluster topology
6. Failed nodes detected via ping/pong
7. Reconnection automatic on network recovery
```

### 7.5.8 Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Single NATS node down | Cluster continues (quorum maintained) |
| Network partition | Split-brain possible if no quorum |
| All NATS down | No cross-server sync, but local ops work |
| Server restarts | Reconnects to NATS, resubscribes |

## 7.6 Google Pub/Sub Event Bus

### 7.6.1 Architecture

```
GOOGLE PUB/SUB EVENT BUS
────────────────────────

┌─────────────┐    ┌─────────────┐
│ Bindplane   │    │ Bindplane   │
│ Server 1    │    │ Server 2    │
│             │    │             │
│ Publisher   │    │ Publisher   │
│ Subscriber  │    │ Subscriber  │
└──────┬──────┘    └──────┬──────┘
       │                  │
       ▼                  ▼
┌─────────────────────────────────────┐
│      GOOGLE CLOUD PUB/SUB           │
│                                     │
│  Topic: bindplane-management        │
│  ┌─────────────────────────────┐    │
│  │ Subscription: bp-server-1   │    │
│  └─────────────────────────────┘    │
│  ┌─────────────────────────────┐    │
│  │ Subscription: bp-server-2   │    │
│  └─────────────────────────────┘    │
│                                     │
│  Each server has OWN subscription   │
│  (not shared - each gets all msgs)  │
└─────────────────────────────────────┘
```

### 7.6.2 Configuration

```yaml
eventBus:
  type: googlePubSub
  googlePubSub:
    projectID: "my-management-project"
    topic: "bindplane-management"
    credentialsFile: "/etc/bindplane/pubsub-sa.json"
    # OR use ADC (Workload Identity, Compute Engine SA)
```

### 7.6.3 IAM Permissions Required

| Role | Permission | Purpose |
|------|------------|---------|
| `pubsub.publisher` | `pubsub.topics.publish` | Publish events |
| `pubsub.subscriber` | `pubsub.subscriptions.consume` | Consume events |
| `pubsub.editor` | `pubsub.subscriptions.create/delete` | Manage subscriptions |

### 7.6.4 Subscription Lifecycle

```
SUBSCRIPTION BEHAVIOR
─────────────────────

1. Server starts → Creates subscription (if not exists)
   Name: "bindplane-{hostname}-{pid}"
   
2. Server subscribes to topic "bindplane-management"
   - Each server gets independent subscription
   - Each receives ALL messages (not shared)
   
3. On shutdown → Attempts to delete subscription
   - Best effort (may not complete on crash)
   
4. Orphaned subscriptions → Manual cleanup needed
```

### 7.6.5 Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Pub/Sub quota exceeded | Publish fails, events lost |
| Network to Google down | No cross-server sync |
| Subscription deleted | Server recreates on restart |
| IAM permissions revoked | Auth errors, sync stops |

## 7.7 Event Types

### 7.7.1 Published Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `configuration.changed` | Config created/updated/deleted | Config name, revision |
| `collector.registered` | New collector enrolled | Collector ID, project |
| `collector.status_changed` | Heartbeat expiry, reconnect | Collector ID, status |
| `rollout.started` | Rollout initiated | Rollout ID, config, fleet |
| `rollout.completed` | Rollout finished | Rollout ID, status |
| `agent_version.registered` | New version uploaded | Version, platform |

### 7.7.2 Event Delivery Guarantees

| Bus Type | Ordering | Delivery | Persistence |
|----------|----------|----------|-------------|
| Local | FIFO (in-process) | At-least-once | No |
| NATS | Per-subject | At-most-once | No |
| Pub/Sub | Per-key | At-least-once | Yes (7 days) |

**No quorum-based delivery** - Events are fire-and-forget.

## 7.8 Configuration Comparison

| Aspect | Local | NATS | Google Pub/Sub |
|--------|-------|------|----------------|
| HA Support | ❌ | ✅ | ✅ |
| External Dependency | None | NATS cluster | Google Cloud |
| Persistence | ❌ | ❌ (core NATS) | ✅ |
| TLS | N/A | ✅ | ✅ (Google) |
| Monitoring | In-process | HTTP 8222 | Cloud Monitoring |
| Cost | Free | Self-hosted | Per-message |
| Setup Complexity | Zero | Medium | Low (if in GCP) |

## 7.9 Verification

**Verification: DOCS**  
**Source:** [Event Bus Documentation](https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus)  
**Version:** v1.105.0

**Verification: SPEC**  
**Source:** [NATS Documentation](https://docs.nats.io/)  
**Version:** 2.10+

**Verification: SPEC**  
**Source:** [Google Pub/Sub Documentation](https://cloud.google.com/pubsub/docs)  
**Version:** Current

**Verification: LAB**  
**Tested:** Local event bus (standalone)  
**Environment:** v1.105.1  
**Date:** 2026-12-03

**UNVERIFIED:** NATS cluster, Pub/Sub event bus - requires multi-server lab

## 7.10 References

- [Event Bus Documentation](https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus)
- [NATS as Event Bus](https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus)
- [Kubernetes Event Bus](https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus)
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [NATS Documentation](https://docs.nats.io/)
- [Google Pub/Sub](https://cloud.google.com/pubsub/docs)
- Evidence: `evidence/cli-help/serve-full.txt` (NATS flags)