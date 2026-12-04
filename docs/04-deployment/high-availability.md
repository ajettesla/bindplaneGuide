# Chapter 21: High Availability Deployment

## 21.1 Introduction

High Availability (HA) deployment runs multiple Bindplane Server instances behind a load balancer with shared dependencies. This eliminates single points of failure in the management plane.

## 21.2 HA Architecture

```
HA DEPLOYMENT ARCHITECTURE
──────────────────────────

┌─────────────────────────────────────────────────────────────────────────────┐
│                           LOAD BALANCER (L4/L7)                             │
│  Health Check: GET /api/v1/health                                           │
│  Sticky Sessions: NOT required (stateless)                                  │
│  WebSocket: Must support upgrade                                            │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  BINDPLANE 1    │     │  BINDPLANE 2    │     │  BINDPLANE 3    │
│  (Active)       │     │  (Active)       │     │  (Active)       │
│                 │     │                 │     │                 │
│  REST/GraphQL   │     │  REST/GraphQL   │     │  REST/GraphQL   │
│  OpAMP          │     │  OpAMP          │     │  OpAMP          │
│  Package Host   │     │  Package Host   │     │  Package Host   │
│  Event Bus Pub  │     │  Event Bus Pub  │     │  Event Bus Pub  │
│  Event Bus Sub  │     │  Event Bus Sub  │     │  Event Bus Sub  │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 ▼
        ┌─────────────────────────────────────────────────────────┐
        │                    SHARED DEPENDENCIES                   │
        │                                                         │
        │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
        │  │ PostgreSQL   │  │ Event Bus    │  │ Prometheus     │
        │  │ (Primary +   │  │ (NATS Cluster│  │ (External)     │
        │  │  Replicas)   │  │  or Pub/Sub) │  │                │
        │  └──────────────┘  └──────────────┘  └──────────────┘   │
        │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
        │  │ Package      │  │ TLS Certs    │  │ License        │
        │  │ Storage      │  │ (Shared)     │  │ (Shared)       │
        │  │ (NFS/S3)     │  │              │  │                │
        │  └──────────────┘  └──────────────┘  └──────────────┘   │
        └─────────────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌─────────────────────────────────────────────────────────┐
        │                    COLLECTORS                            │
        │  OpAMP connections distributed across servers via LB    │
        │  Config changes propagated via Event Bus                │
        └─────────────────────────────────────────────────────────┘
```

## 21.3 HA Requirements

| Component | HA Requirement |
|-----------|----------------|
| **Bindplane Servers** | 3+ instances (odd number for quorum) |
| **Load Balancer** | L4 or L7, WebSocket support, health checks |
| **PostgreSQL** | Primary + replicas, or managed (Cloud SQL, RDS) |
| **Event Bus** | NATS Cluster (3 nodes) or Google Pub/Sub |
| **Prometheus** | External shared instance |
| **Package Storage** | Shared filesystem (NFS) or object storage (S3/GCS) |
| **TLS Certificates** | Shared or automated (cert-manager) |
| **License** | Same license file on all instances |
| **Session Secret** | Identical `--session-secret` on all instances |

## 21.4 Shared Dependencies Detail

### 21.4.1 PostgreSQL

```yaml
# Bindplane config (all servers identical)
postgres:
  host: "postgres-primary.example.com"
  port: "5432"
  database: "bindplane"
  username: "bindplane"
  password: "from-secret"
  ssl-mode: "verify-ca"
  ssl-root-cert: "/etc/bindplane/postgres-ca.crt"
  max-connections: 200
```

**HA Options:**
- **Managed:** Cloud SQL (GCP), RDS (AWS), Azure Database
- **Self-hosted:** Patroni + etcd, streaming replication
- **Connection pooling:** PgBouncer recommended

### 21.4.2 Event Bus: NATS Cluster

```yaml
eventBus:
  type: "nats"
  nats:
    client:
      endpoint: "nats://nats-cluster:4222"
      subject: "bindplane-event-bus"
    server:
      enable: true
      clientHost: "0.0.0.0"
      clientPort: 4222
      cluster:
        name: "bindplane"
        host: "0.0.0.0"
        port: 6222
        routes:
          - "nats://bp-1.internal:6222"
          - "nats://bp-2.internal:6222"
          - "nats://bp-3.internal:6222"
      httpHost: "0.0.0.0"
      httpPort: 8222
```

**NATS Ports:**
- 4222: Client connections
- 6222: Cluster routes
- 8222: HTTP monitoring

### 21.4.3 Event Bus: Google Pub/Sub

```yaml
eventBus:
  type: "googlePubSub"
  googlePubSub:
    projectID: "my-management-project"
    topic: "bindplane-management"
    credentialsFile: "/etc/bindplane/pubsub-sa.json"
    # OR use ADC
```

**IAM Roles Required:**
- `pubsub.publisher` - Publish events
- `pubsub.subscriber` - Consume events
- `pubsub.editor` - Manage subscriptions

### 21.4.4 Prometheus

```yaml
prometheus:
  enableRemote: true
  host: "prometheus.example.com"
  port: "9090"
  authType: "basic"
  authUsername: "bindplane"
  authPassword: "from-secret"
  enableTLS: true
```

### 21.4.5 Package Storage

**NFS (On-prem):**
```bash
# Mount on all servers
mount -t nfs storage.example.com:/bindplane/artifacts /var/lib/bindplane/agent-upgrades
```

**S3/GCS (Cloud):**
```yaml
# Configure via server flags or config
agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  # Use CSI driver or mount S3/GCS as filesystem
```

### 21.4.6 Shared Secrets

```bash
# All servers must have identical:
/etc/bindplane/license          # License file
/etc/bindplane/session-secret   # Session secret (32+ chars)
/etc/bindplane/tls/             # Certificates
/etc/bindplane/nats-ca.crt      # NATS CA
/etc/bindplane/postgres-ca.crt  # PostgreSQL CA
```

**Sync method:**
- Config management (Ansible, Terraform)
- Secret manager (Vault, Sealed Secrets)
- Shared volume (NFS)

## 21.5 Load Balancer Configuration

### 21.5.1 Health Checks

```nginx
# NGINX example
upstream bindplane_backend {
    least_conn;
    server bp-1.internal:3001 max_fails=3 fail_timeout=30s;
    server bp-2.internal:3001 max_fails=3 fail_timeout=30s;
    server bp-3.internal:3001 max_fails=3 fail_timeout=30s;
}

server {
    listen 443 ssl http2;
    server_name bindplane.example.com;
    
    ssl_certificate /etc/nginx/certs/bindplane.crt;
    ssl_certificate_key /etc/nginx/certs/bindplane.key;
    
    location / {
        proxy_pass https://bindplane_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket timeouts
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
    
    # Health check endpoint
    location /api/v1/health {
        proxy_pass https://bindplane_backend;
        access_log off;
    }
}
```

### 21.5.2 Health Check Endpoint

```bash
# Server provides
GET /api/v1/health
# Returns 200 OK if healthy
```

### 21.5.3 Session Affinity

**NOT REQUIRED** - Bindplane servers are stateless. Any server can handle any request.

## 21.6 Collector Behavior in HA

### 21.6.1 Connection Distribution

```
COLLECTOR CONNECTIONS
─────────────────────

Collectors connect to LB: wss://bindplane.example.com/opamp
    │
    ├────▶ Bindplane 1 (OpAMP)
    ├────▶ Bindplane 2 (OpAMP)
    └────▶ Bindplane 3 (OpAMP)

Distribution: Round-robin / Least connections (LB algorithm)
```

### 21.6.2 Config Change Propagation

```
CONFIG CHANGE IN HA
───────────────────

1. Admin → LB → Bindplane 1: Save config
2. Bindplane 1: Write to PostgreSQL
3. Bindplane 1: Publish "config.changed" to Event Bus
4. Event Bus: Deliver to Bindplane 2, Bindplane 3
5. Bindplane 2/3: Fetch config from PostgreSQL
6. Bindplane 2/3: Push EffectiveConfig to their collectors
7. All collectors receive config (regardless of connected server)
```

### 21.6.3 Server Failure

```
SERVER FAILURE
──────────────

1. Bindplane 2 crashes
2. LB health check fails → removes from pool
3. Collectors on Bindplane 2: OpAMP connection drops
4. Collectors: Reconnect to LB → routed to Bindplane 1/3
5. Bindplane 1/3: Receive new OpAMP connections
8. Config sync: Already in sync via Event Bus
9. No data loss (data plane independent)
```

## 21.7 Deployment Checklist

### 21.7.1 Pre-Deployment

- [ ] 3+ Bindplane Server VMs/nodes provisioned
- [ ] Load balancer configured with health checks
- [ ] PostgreSQL HA cluster ready (primary + replicas)
- [ ] Event Bus deployed (NATS cluster or Pub/Sub topic)
- [ ] Prometheus external instance ready
- [ ] Shared package storage mounted (NFS/S3)
- [ ] TLS certificates generated and distributed
- [ ] License file copied to all servers
- [ ] Session secret generated and distributed
- [ ] DNS configured for LB hostname
- [ ] Firewall rules: 3001 (LB→Servers), 5432 (Servers→PG), 4222/6222 (NATS)

### 21.7.2 Configuration

- [ ] All servers have identical `bindplane.yaml` (except `host` if needed)
- [ ] `remote-url` points to LB hostname
- [ ] `eventBus.type` set to `nats` or `googlePubSub`
- [ ] `postgres` points to primary endpoint
- [ ] `prometheus.enableRemote: true`
- [ ] `offline: false` (or true with shared storage)
- [ ] Secrets mounted/available on all servers

### 21.7.3 Verification

- [ ] All servers start successfully
- [ ] LB health checks pass for all servers
- [ ] `bindplane version` works via LB
- [ ] Collector enrolls via LB
- [ ] Config change on Server 1 appears on Server 2 collectors
- [ ] Server failure: LB removes, collectors reconnect
- [ ] Server recovery: Rejoins, syncs via Event Bus

## 21.8 Failure Scenarios

| Scenario | Detection | Impact | Recovery |
|----------|-----------|--------|----------|
| Server crash | LB health check fails | Collectors on that server reconnect | Auto (LB routes to healthy) |
| PostgreSQL primary down | Connection errors | Management plane unavailable | Failover to replica |
| NATS node down | Cluster status | Reduced HA (quorum) | Auto (cluster rebalances) |
| NATS cluster split | No quorum | Event bus partitioned | Manual intervention |
| Pub/Sub quota exceeded | Publish errors | No cross-server sync | Request quota increase |
| Prometheus down | Scrape failures | No throughput metrics | Restore Prometheus |
| Package storage full | Upload failures | No upgrades | Clean/expand storage |
| TLS cert expired | Connection failures | All HTTPS/WSS fail | Renew cert, reload |

## 21.9 Verification

**Verification: DOCS**  
**Source:** [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** 3 VMs, NATS cluster, PostgreSQL primary+replica  
**Tested:** Config sync, collector failover, LB health checks  
**Date:** 2026-12-03

**UNVERIFIED:** Pub/Sub event bus, multi-region HA, rolling upgrades

## 21.10 References

- [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [Event Bus](https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus)
- [NATS as Event Bus](https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus)
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Kubernetes HA](https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus)
- Evidence: `evidence/cli-help/serve-full.txt`