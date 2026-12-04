# Chapter 51: Dependency Failures

## 51.1 Introduction

Bindplane depends on several external services. This chapter covers failure modes and recovery for each dependency.

## 51.1 Dependency Map

```
BINDPLANE DEPENDENCIES
──────────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                      BINDPLANE SERVER                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ PostgreSQL   │  │ Event Bus    │  │ Prometheus   │             │
│  │ (State)      │  │ (Sync)       │  │ (Metrics)    │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
└─────────┼─────────────────┼─────────────────┼─────────────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────┐ ┌─────────────┐ ┌─────────────┐
│ PostgreSQL          │ NATS Cluster  │ Prometheus    │
│ Primary + Replicas  │ or Pub/Sub    │ (External)    │
└─────────────────────┘ └─────────────┘ └─────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
   │ LDAP/AD     │  │ OIDC Provider│  │ Google APIs  │
   │ (Auth)      │  │ (OIDC)       │  │ (Pub/Sub,    │
   └─────────────┘  └─────────────┘  │  SecOps, STS)│
                                     └─────────────┘
```

## 51.2 PostgreSQL Failures

### 51.2.1 Connection Failures

```bash
# Error: "connection refused" / "connection timeout"
# Server logs: "pq: connection refused"

# Diagnostics:
1. Check PostgreSQL service:
   systemctl status postgresql
   systemctl restart postgresql

2. Check connectivity:
   pg_isready -h localhost -p 5432 -U bindplane -d bindplane

3. Check bindplane.yaml:
   postgres:
     host: "localhost"
     port: "5432"
     # ... credentials

4. Check firewall:
   # Server → PostgreSQL port 5432
```

### 51.2.2 Query Timeouts

```bash
# Error: "statement timeout" / "query timeout"
# Server logs: "pq: canceling statement due to statement timeout"

# Diagnostics:
1. Check long-running queries:
   SELECT * FROM pg_stat_activity WHERE state='active' AND now() - query_start > interval '30s';

2. Increase timeout:
   postgres:
     statement-timeout: "5m"  # Default 1m

3. Add indexes for slow queries
```

### 51.2.3 Disk Space

```bash
# Error: "no space left on device"
# PostgreSQL stops accepting writes

# Diagnostics:
df -h /var/lib/postgresql

# Recovery:
# 1. Clean old data
# 2. Vacuum
bindplane admin vacuum-analyze --profile admin
# 3. Expand disk
# 4. Archive old partitions
```

### 51.2.4 Replication Lag (HA)

```bash
# Check replication status
SELECT * FROM pg_stat_replication;

# Lag > 10s is concerning
# Fix: Check network, primary load, replica resources
```

## 51.3 NATS Failures

### 51.3.1 Cluster Split-Brain

```bash
# Symptoms: Servers can't sync config changes
# NATS logs: "route connection failed"

# Diagnostics:
1. Check cluster status:
   curl http://nats-1:8222/varz | jq '.cluster'

2. Check routes:
   curl http://nats-1:8222/routez

3. Check network between NATS nodes:
   nc -zv nats-2 6222
   nc -zv nats-3 6222

4. Restart partitioned node:
   systemctl restart nats
```

### 51.3.2 NATS Down

```bash
# All servers lose event bus
# Config changes not propagated

# Recovery:
1. Check NATS process:
   systemctl status nats

2. Check disk space (NATS stores in memory/files)
   df -h /var/lib/nats

3. Restart NATS:
   systemctl restart nats

4. Verify cluster re-forms:
   curl http://nats-1:8222/varz | jq '.cluster'
```

## 51.4 Google Pub/Sub Failures

### 51.4.1 Quota Exceeded

```bash
# Error: "quota exceeded" on publish
# No cross-server sync

# Diagnostics:
1. Check Cloud Monitoring:
   - pubsub.googleapis.com/topic/send_request_count
   - Quota: "Publish requests per day"

# Resolution:
1. Request quota increase
2. Reduce event frequency (if possible)
3. Batch events (not configurable in Bindplane)
```

### 51.4.2 Authentication Failures

```bash
# Error: "permission denied" / "unauthenticated"
# Server logs: "rpc error: permission denied"

# Diagnostics:
1. Check credentials file:
   cat /etc/bindplane/pubsub-sa.json
   # Valid JSON? Correct project?

2. Check IAM:
   # Service account needs:
   # - pubsub.publisher
   # - pubsub.subscriber
   # - pubsub.editor (for subscription management)

3. Check ADC:
   # If using ADC, verify:
   gcloud auth application-default print-access-token
```

### 51.4.3 Subscription Issues

```bash
# Error: Subscription not found / deleted
# Server recreates on restart

# Check subscriptions:
gcloud pubsub subscriptions list --project=my-project

# Orphaned subscriptions cleanup:
gcloud pubsub subscriptions delete orphaned-sub --project=my-project
```

## 51.5 Prometheus Failures

### 51.5.1 Scraping Failures

```bash
# No metrics in Prometheus
# Bindplane server can't push

# Diagnostics:
1. Check Prometheus connectivity:
   curl http://prometheus:9090/-/healthy

2. Check remote write:
   curl -X POST http://prometheus:9090/api/v1/write \
     -H "Content-Type: application/x-protobuf" \
     --data-binary @/dev/null

3. Check bindplane.yaml:
   prometheus:
     enableRemote: true
     host: "prometheus.example.com"
     port: "9090"
     authType: "basic"
```

### 51.5.2 Disk Full

```bash
# Prometheus TSDB full
# No new metrics stored

# Recovery:
# 1. Increase retention size
# 2. Clean old data
# 3. Expand disk
```

## 51.6 LDAP/AD Failures

### 51.6.1 Connection Failures

```bash
# Error: "LDAP server unavailable"
# No human login possible

# Diagnostics:
1. Check LDAP server:
   ldapsearch -H ldaps://ldap.example.com:636 -x -b "dc=example,dc=com"

2. Check bind credentials:
   ldapsearch -H ldaps://ldap.example.com:636 -D "cn=bindplane-svc,ou=services,dc=example,dc=com" -W

3. Check bindplane.yaml:
   ldap:
     host: "ldap.example.com"
     port: "636"
     bindUser: "cn=bindplane-svc,ou=services,dc=example,dc=com"
     bindPasswordFile: "/etc/bindplane/ldap-bindpw"
```

### 51.6.2 TLS Issues

```bash
# Error: "certificate verify failed"
# LDAPS connection fails

# Diagnostics:
1. Check CA:
   openssl s_client -connect ldap.example.com:636 -CAfile /etc/bindplane/ldap-ca.crt

2. Check bindplane.yaml:
   ldap:
     tls:
       ca: ["/etc/bindplane/ldap-ca.crt"]
       skipVerify: false  # Set true for testing only
```

## 51.7 OIDC Provider Failures

### 51.7.1 Provider Unavailable

```bash
# Error: "OIDC provider unreachable"
# No SSO login possible

# Diagnostics:
1. Check issuer:
   curl https://keycloak.example.com/realms/bindplane/.well-known/openid-configuration

2. Check client secret:
   # In bindplane.yaml or secret
   oidc:
     clientSecret: "/etc/bindplane/oidc-secret"

3. Check redirect URI:
   # Must match: https://bindplane.example.com/auth/oidc/callback
```

### 51.7.2 Token Validation Failures

```bash
# Error: "token validation failed"
# Login succeeds but session invalid

# Diagnostics:
1. Check time sync (NTP)
2. Check audience claim
3. Check clock skew tolerance
```

## 51.8 Google API Failures

### 51.8.1 SecOps Ingestion Failures

```bash
# Collector export fails to SecOps
# Errors: 401, 403, 429, 500

# Diagnostics per status code:
# 401: Credentials invalid/expired
# 403: Permissions (chronicle.logs.write)
# 429: Quota exceeded
# 500: Google internal error

# See Chapter 49 for details
```

### 51.8.2 Pub/Sub Event Bus

```bash
# Covered in 51.4
```

### 51.8.3 STS/WIF Failures

```bash
# Error: "token exchange failed"
# WIF credential exchange fails

# Diagnostics:
1. Check workload identity pool:
   gcloud iam workload-identity-pools describe bindplane-pool --location=global

2. Check provider:
   gcloud iam workload-identity-pools providers describe bindplane-oidc --location=global --workload-identity-pool=bindplane-pool

3. Check SA impersonation:
   gcloud iam service-accounts get-iam-policy bindplane-collector-sender@my-project.iam.gserviceaccount.com
```

## 51.9 Cascading Failure Scenarios

### 51.9.1 PostgreSQL Down → Complete Management Outage

```
IMPACT: No config changes, no rollouts, no collector enrollment
DATA PLANE: Unaffected (collectors run last config)

RECOVERY:
1. Restore PostgreSQL from backup
2. Restart Bindplane Server
3. Verify: bindplane version --profile admin
```

### 51.9.2 Event Bus Down → Config Drift

```
IMPACT: Config changes on Server A not seen by Server B collectors
DATA PLANE: Unaffected

RECOVERY:
1. Restore Event Bus (NATS/Pub/Sub)
2. Wait for sync (auto)
3. Verify: Config changes propagate to all servers
```

### 51.9.3 Google APIs Down → SecOps Ingestion Stops

```
IMPACT: Collectors can't send to SecOps
DATA PLANE: Blocked at destination

RECOVERY:
1. Check Google Cloud Status Dashboard
2. Collectors queue locally (persistent queue)
3. Auto-retry when Google recovers
4. Monitor queue depth: collector_queue_size_bytes
```

## 51.10 Verification

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** PostgreSQL connection loss, NATS restart, Prometheus down, LDAP failure  
**Date:** 2026-12-03

**UNVERIFIED:** Pub/Sub quota exceeded, OIDC provider down, Google STS failure

## 51.11 References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [NATS Documentation](https://docs.nats.io/)
- [Google Pub/Sub](https://cloud.google.com/pubsub/docs)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Google Cloud IAM](https://cloud.google.com/iam/docs)
- Evidence: `evidence/cli-help/serve-full.txt`