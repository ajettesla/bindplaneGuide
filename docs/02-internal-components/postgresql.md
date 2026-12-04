# Chapter 6: PostgreSQL

## 6.1 Introduction

PostgreSQL is the **sole durable storage** for Bindplane's management state. All configurations, collector registrations, users, roles, API keys, audit logs, and rollout history live in PostgreSQL.

## 6.2 What PostgreSQL Stores

```
MANAGEMENT STATE (PostgreSQL)
─────────────────────────────
┌─────────────────────────────────────────────────────────────────────┐
│  CORE RESOURCES                                                     │
├─────────────────────────────────────────────────────────────────────┤
│  configurations       │  Draft + published revisions, YAML content │
│  collectors           │  Registration, status, labels, config ref  │
│  sources              │  Instance definitions (file, syslog, etc)  │
│  processors           │  Instance definitions (filter, transform)  │
│  destinations         │  Instance definitions (SecOps, Splunk)     │
│  extensions           │  Instance definitions (health, storage)    │
│  connectors           │  Instance definitions (pipeline links)     │
│  fleets               │  Label selectors, assigned configs         │
│  gateways             │  Gateway resources, assigned configs       │
│  blueprints           │  Template definitions                      │
├─────────────────────────────────────────────────────────────────────┤
│  IDENTITY & ACCESS                                                  │
├─────────────────────────────────────────────────────────────────────┤
│  users                │  Accounts, profile data                    │
│  memberships          │  Org/Project membership + role             │
│  api_keys             │  Classic + scoped keys, permissions, TTL   │
│  secret_keys          │  Collector enrollment keys (hashed)        │
├─────────────────────────────────────────────────────────────────────┤
│  OPERATIONS                                                         │
├─────────────────────────────────────────────────────────────────────┤
│  rollouts             │  Definitions, status, per-collector state  │
│  audit_events         │  Admin actions (who, what, when, result)   │
│  notifications        │  System alerts, rollout completions        │
│  recordings           │  Configuration snapshots                   │
├─────────────────────────────────────────────────────────────────────┤
│  VERSIONING & METADATA                                              │
├─────────────────────────────────────────────────────────────────────┤
│  agent_versions       │  Registered collector versions, metadata   │
│  resource_types       │  Seeded source/processor/destination types │
│  migrations           │  Schema migration history                  │
├─────────────────────────────────────────────────────────────────────┤
│  ORGANIZATION                                                       │
├─────────────────────────────────────────────────────────────────────┤
│  organizations        │  Org settings, edition                     │
│  projects             │  Project definitions, org linkage          │
└─────────────────────────────────────────────────────────────────────┘
```

## 6.3 What PostgreSQL Does NOT Store

| Not Stored | Where It Lives |
|------------|----------------|
| Production telemetry (logs/metrics/traces) | Destinations (SecOps, Splunk, etc.) |
| Collector runtime metrics | Prometheus (separate) |
| Collector binary artifacts | Filesystem (`agent-upgrades-folder`) |
| Transform Agent binaries | Filesystem (`transform-agents-folder`) |
| TLS certificates/keys | Filesystem or secret manager |
| Runtime caches | In-memory (Redis not used) |

## 6.4 Database Schema Overview

### 6.4.1 Key Tables (Logical)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SCHEMA OVERVIEW                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  organizations                                                      │
│  ├── projects                                                       │
│  │   ├── configurations                                             │
│  │   │   └── configuration_revisions                               │
│  │   ├── collectors                                                 │
│  │   ├── sources                                                    │
│  │   ├── processors                                                 │
│  │   ├── destinations                                               │
│  │   ├── extensions                                                 │
│  │   ├── connectors                                                 │
│  │   ├── fleets                                                     │
│  │   ├── gateways                                                   │
│  │   ├── blueprints                                                 │
│  │   ├── api_keys                                                   │
│  │   ├── secret_keys                                                │
│  │   ├── rollouts                                                   │
│  │   │   └── rollout_collector_status                              │
│  │   ├── audit_events                                               │
│  │   ├── notifications                                              │
│  │   ├── recordings                                                 │
│  │   └── agent_versions                                            │
│  │                                                                   │
│  ├── users                                                          │
│  ├── memberships (org + project)                                    │
│  └── migrations                                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.4.2 Configuration Versioning

```
configurations
──────────────
id, name, project_id, current_revision, created_at, updated_at

configuration_revisions
───────────────────────
id, configuration_id, revision_number, yaml_content, 
is_draft, created_by, created_at

Rollout references configuration_revision by ID
```

## 6.5 Connection Configuration

### 6.5.1 Server-Side (bindplane.yaml)

```yaml
postgres:
  host: "localhost"              # --postgres-host
  port: "5432"                   # --postgres-port
  database: "bindplane"          # --postgres-database
  username: "bindplane"          # --postgres-username
  password: "changeme"           # --postgres-password (or env)
  schema: "public"               # --postgres-schema
  ssl-mode: "disable"            # --postgres-ssl-mode
  ssl-cert: ""                   # --postgres-ssl-cert
  ssl-key: ""                    # --postgres-ssl-key
  ssl-root-cert: ""              # --postgres-ssl-root-cert
  max-connections: 100           # --postgres-max-connections
  max-idle-connections: 50       # --postgres-max-idle-connections
  max-idle-time: "1m"            # --postgres-max-idle-time
  max-lifetime: "6h"             # --postgres-max-lifetime
  connect-timeout: "30s"         # --postgres-connect-timeout
  statement-timeout: "1m"        # --postgres-statement-timeout
```

### 6.5.2 Connection Pool

- **Pool Size:** `--postgres-max-connections` (default 100)
- **Idle Connections:** `--postgres-max-idle-connections` (default 50)
- **Max Idle Time:** `--postgres-max-idle-time` (default 1m)
- **Max Lifetime:** `--postgres-max-lifetime` (default 6h)

### 6.5.3 SSL Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `disable` | No SSL | Local dev, trusted network |
| `require` | SSL, no cert verify | Cloud managed (RDS, Cloud SQL) |
| `verify-ca` | SSL + verify CA | Self-signed CA |
| `verify-full` | SSL + verify CA + hostname | Production with valid certs |

## 6.6 HA Deployment

### 6.6.1 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    POSTGRESQL HA                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Bindplane Server 1                                                 │
│  Bindplane Server 2                                                 │
│  Bindplane Server 3              ┌──────────────────┐              │
│         │                         │  Primary         │              │
│         │            ┌────────────│  (Read/Write)    │              │
│         └────────────┤            │  ┌────────────┐  │              │
│                      │            │  │ WAL Sender │  │              │
│                      │            │  └──────┬─────┘  │              │
│                      │            └─────────┼────────┘              │
│                      │                      │                       │
│                      │          ┌───────────┼───────────┐          │
│                      │          ▼           ▼           ▼          │
│                      │  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│                      │  │ Replica 1│  │ Replica 2│  │ Replica 3│  │
│                      │  │(Read-only)│  │(Read-only)│ │(Read-only)│ │
│                      │  └──────────┘  └──────────┘  └──────────┘  │
│                      │                                             │
│                      └────────────────────────────────────────────┘ │
│                                                                     │
│  Connection: All servers connect to Primary for writes             │
│  Reads: Can use replicas (if configured)                           │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.6.2 Managed PostgreSQL Options

| Provider | Service | HA Features |
|----------|---------|-------------|
| AWS | RDS for PostgreSQL | Multi-AZ, read replicas, automated backup |
| GCP | Cloud SQL for PostgreSQL | HA config, read replicas, PITR |
| Azure | Database for PostgreSQL | Zone-redundant HA, read replicas |
| Self-hosted | Patroni + etcd | Auto-failover, synchronous replication |

## 6.7 Migrations

### 6.7.1 Migration System

Bindplane uses a dual migration system:
1. **SQL Migrations** - Schema changes (tables, indexes, constraints)
2. **Go Data Migrations** - Data transformations, seeding

### 6.7.2 Commands

```bash
# Check migration status
bindplane migrate --status --profile admin

# Run all pending migrations (interactive)
bindplane migrate --profile admin

# Run non-interactively
bindplane migrate -y --profile admin

# Run only SQL migrations
bindplane migrate --skip-go-migrations --profile admin

# Run to specific version
bindplane migrate 20240101000000 --profile admin
```

### 6.7.3 Migration Safety

| Rule | Description |
|------|-------------|
| **Backup first** | Always `pg_dump` before migrating |
| **Maintenance window** | Run during low-activity period |
| **Test in staging** | Verify migrations on clone first |
| **Rollback plan** | Know how to restore from backup |
| **Sequential** | Run on one server at a time in HA |

## 6.8 Backup & Recovery

### 6.8.1 Backup Strategy

```bash
# Full backup (recommended daily)
pg_dump -h localhost -U bindplane -d bindplane \
  --format=custom --compress=9 \
  --file=bindplane-$(date +%F_%H-%M).dump

# Schema only (for migration testing)
pg_dump -h localhost -U bindplane -d bindplane \
  --schema-only --file=schema-$(date +%F).sql

# Data only (for partial restore)
pg_dump -h localhost -U bindplane -d bindplane \
  --data-only --table=configurations --table=collectors \
  --file=data-$(date +%F).sql
```

### 6.8.2 Recovery Procedure

```bash
# 1. Stop Bindplane Server
systemctl stop bindplane

# 2. Restore database
pg_restore -h localhost -U bindplane -d bindplane \
  --clean --if-exists \
  bindplane-2026-12-03_02-00.dump

# 3. Verify critical tables
psql -h localhost -U bindplane -d bindplane -c "SELECT count(*) FROM configurations;"
psql -h localhost -U bindplane -d bindplane -c "SELECT count(*) FROM collectors;"

# 4. Start Bindplane Server
systemctl start bindplane

# 5. Verify server health
bindplane version --profile admin
bindplane get collectors --profile admin | head -5
```

### 6.8.3 Point-in-Time Recovery (PITR)

If using managed PostgreSQL with WAL archiving:
1. Restore base backup
2. Replay WAL to desired timestamp
3. Verify data consistency

## 6.9 Maintenance

### 6.9.1 Vacuum & Analyze

```bash
# Check vacuum stats
bindplane admin vacuum-stats --profile admin

# Manual vacuum analyze
bindplane admin vacuum-analyze --profile admin
```

**Autovacuum should be enabled** on PostgreSQL. Monitor:
- `n_dead_tup` vs `n_live_tup` (should be < 20%)
- `last_vacuum`, `last_autovacuum` timestamps
- Table bloat (`pgstattuple` extension)

### 6.9.2 Index Maintenance

```sql
-- Check index usage
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND schemaname = 'public';

-- Check table bloat
SELECT schemaname, tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size,
  pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as table_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### 6.9.3 Retention Policies

| Data | Retention | Cleanup |
|------|-----------|---------|
| Audit events | 30 days (configurable) | Automatic (server) |
| Rollup summaries | 365 days (configurable) | Automatic (server) |
| Collector throughput | Prometheus retention | Prometheus config |
| Configuration revisions | Unlimited | Manual if needed |

## 6.10 Verification

**Verification: LAB**  
**Environment:** PostgreSQL 15 + Bindplane v1.105.1  
**Tested:** Backup/restore, migration, vacuum  
**Date:** 2026-12-03

**Verification: DOCS**  
**Source:** [PostgreSQL Documentation](https://www.postgresql.org/docs/)  
**Version:** 15+

**Verification: SPEC**  
**Source:** Bindplane migration code (Go)  
**Version:** v1.105.0

## 6.11 References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [Kubernetes Server Components](https://docs.bindplane.com/deployment/kubernetes/server/components)
- Evidence: `evidence/cli-help/serve-full.txt` (PostgreSQL flags)