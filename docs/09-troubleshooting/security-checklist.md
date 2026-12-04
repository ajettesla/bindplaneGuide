# Chapter 53: Security and Production Checklist

## 53.1 Introduction

Comprehensive security hardening and production readiness checklist for Bindplane deployments.

## 53.1 Infrastructure Security

### 53.1.1 Network Segmentation

| Zone | Components | Access |
|------|------------|--------|
| **Management** | Bindplane Server, PostgreSQL, Event Bus | Internal only, VPN/bastion |
| **DMZ** | OpAMP Gateway, Telemetry Gateway | Internet-facing (limited) |
| **Collector** | Edge collectors | Outbound to gateway/server only |
| **Destination** | SecOps, Splunk, etc. | Outbound only |

### 53.1.2 Firewall Rules

```bash
# Bindplane Server
# Inbound: 3001/tcp (HTTPS/OpAMP) from collectors, CLI, browsers
# Outbound: 5432/tcp (PostgreSQL), 4222/6222 (NATS), 443 (Google APIs), 9090 (Prometheus)

# Collectors
# Outbound: 3001/tcp (OpAMP to server/gateway), 443 (SecOps), 4317/4318 (Gateway)

# Gateways
# Inbound: 4317/4318 (OTLP from edges), 4320 (OpAMP from edges)
# Outbound: 3001 (OpAMP to server), 443 (Destinations)
```

### 53.1.3 TLS Everywhere

| Connection | TLS Required | Verification |
|------------|--------------|--------------|
| Browser → Server | ✅ | Valid cert, TLS 1.2+ |
| CLI → Server | ✅ | Valid cert |
| Collector → Server | ✅ | mTLS or server cert |
| Collector → Gateway | ✅ | mTLS preferred |
| Server → PostgreSQL | ✅ | verify-ca/verify-full |
| Server → NATS | ✅ | Mutual TLS |
| Server → Pub/Sub | ✅ | Google TLS |
| Collector → SecOps | ✅ | Google TLS |
| LDAP/AD | ✅ | LDAPS (636) |
| OIDC | ✅ | HTTPS |

## 53.2 Identity & Access Management

### 53.2.1 Least Privilege

| Role | Max Permissions |
|------|-----------------|
| Organization Admin | Full org control |
| Project Admin | Project resources only |
| Project User | Read + assign configs, install collectors |
| Project Viewer | Read-only |
| Scoped API Key | Explicit permissions only |
| Collector Secret | Enrollment only |

### 53.2.2 Credential Management

| Credential | Rotation | Storage |
|------------|----------|---------|
| Bindplane Server TLS | 90 days | Vault/Sealed Secrets |
| PostgreSQL Password | 90 days | Vault |
| Collector Secret Keys | 90 days | `bindplane secret` rotation |
| API Keys (Scoped) | 90 days | UI rotation |
| Service Account Keys | 90 days | WIF preferred |
| TLS Certificates | 90 days | cert-manager/ACME |
| License | Per vendor | Secure storage |

### 53.2.3 Authentication Hardening

```yaml
# Bindplane Server
auth:
  type: "oidc"  # Prefer OIDC over system
  oidc:
    userInfoEnabled: true
    introspectionEnabled: true
    customClaims:
      adminGroupName: "bindplane-admins"

agents:
  auth-type: "secretKey,oauth"
  auth-secret-key-headers: ["X-Bindplane-Authorization", "Authorization"]
```

## 53.3 Collector Security

### 53.3.1 Runtime Identity

| OS | Recommended Account | Permissions |
|----|---------------------|-------------|
| Linux | `otelcol` (non-root) | `systemd-journal`, `adm`, `CAP_DAC_READ_SEARCH` |
| Windows | Dedicated service account | `Event Log Readers`, `Performance Log Users` |

### 53.3.2 File Permissions

```bash
# Linux
sudo chown -R otelcol:otelcol /etc/otelcol-contrib /var/lib/otelcol /var/log/otelcol
sudo chmod 750 /etc/otelcol-contrib
sudo chmod 640 /etc/otelcol-contrib/manager.yaml

# Windows
icacls "C:\Program Files\ObservIQ" /grant "otelcol:(OI)(CI)RX" /T
icacls "C:\ProgramData\ObservIQ" /grant "otelcol:(OI)(CI)F" /T
```

### 53.3.3 Collector Hardening

```yaml
# Resource limits
processors:
  memory_limiter:
    limit_mib: 512
    spike_limit_mib: 128
    ballast_size_mib: 512

  batch:
    timeout: 10s
    send_batch_max_size: 1024

extensions:
  storage:
    directory: /var/lib/otelcol/storage
    compaction:
      directory: /var/lib/otelcol/storage/compaction

# Resource limits in systemd
# [Service]
# MemoryLimit=1G
# CPUQuota=50%
```

## 53.4 Data Protection

### 53.4.1 Encryption at Rest

| Component | Encryption |
|-----------|------------|
| PostgreSQL | Transparent Data Encryption (TDE) or disk encryption |
| Artifact Storage | Disk encryption (LUKS, BitLocker) |
| Logs | Disk encryption |
| Backups | Encrypted at rest (pg_dump custom + GPG) |

### 53.4.2 Encryption in Transit

| Path | Protocol | Cipher Suite |
|------|----------|--------------|
| All HTTPS/WSS | TLS 1.2+ | ECDHE+AES-GCM |
| PostgreSQL | TLS 1.2+ | Server cert verify |
| NATS | TLS 1.2+ | Mutual TLS |
| OTLP | TLS 1.2+ | mTLS preferred |
| Syslog | TLS 1.2+ | RFC 5425 |

### 53.4.3 Secrets Management

| Secret | Storage | Access |
|--------|---------|--------|
| License | File (600) | Bindplane user |
| PostgreSQL Password | Vault / bindplane.yaml | Bindplane user |
| Collector Secrets | PostgreSQL (bcrypt) | Bindplane Server |
| API Keys | PostgreSQL (hashed) | Bindplane Server |
| Service Account Keys | WIF preferred / Vault | Collector runtime |
| TLS Private Keys | File (600) / Vault | Bindplane/Collector user |

## 53.5 Audit & Compliance

### 53.5.1 Audit Logging

```yaml
# Enable audit log collection
sources:
  - bindplane_audit_logs
```

### 53.5.2 Retention

| Data | Retention | Legal Basis |
|------|-----------|-------------|
| Audit Events | 30 days (configurable) | Compliance |
| Collector Logs | 14 days | Operations |
| Server Logs | 30 days | Operations |
| Metrics | 30 days (Prometheus) | Capacity |
| Backups | 30 days (DB), 90 days (artifacts) | Recovery |

### 53.5.3 Access Reviews

```bash
# Monthly
bindplane get users --profile admin
bindplane get organization-users --profile org-admin
bindplane secret get --profile admin
# Review API keys in UI
```

## 53.6 Production Readiness

### 53.6.1 Pre-Launch Checklist

| Category | Item | Verified |
|----------|------|----------|
| **Infrastructure** | HA deployed (3+ servers) | ☐ |
| **Infrastructure** | Load balancer configured | ☐ |
| **Infrastructure** | Shared PostgreSQL (HA) | ☐ |
| **Infrastructure** | Event Bus (NATS/PubSub) | ☐ |
| **Infrastructure** | External Prometheus | ☐ |
| **Infrastructure** | Shared artifact storage | ☐ |
| **Security** | TLS everywhere | ☐ |
| **Security** | mTLS for collector→gateway | ☐ |
| **Security** | OIDC/LDAP configured | ☐ |
| **Security** | WIF for SecOps (no SA keys) | ☐ |
| **Security** | Scoped API keys only | ☐ |
| **Security** | Collector secrets rotated | ☐ |
| **Security** | TLS certs auto-renewed | ☐ |
| **Monitoring** | Prometheus scraping | ☐ |
| **Monitoring** | Alert rules configured | ☐ |
| **Monitoring** | Log aggregation | ☐ |
| **Monitoring** | Audit log collection | ☐ |
| **Backup** | Daily DB backup | ☐ |
| **Backup** | Config exports | ☐ |
| **Backup** | Artifact backup | ☐ |
| **Backup** | Monthly restore test | ☐ |
| **Operations** | Runbook documented | ☐ |
| **Operations** | On-call rotation | ☐ |
| **Operations** | Escalation path | ☐ |
| **Compliance** | Audit logs to SecOps | ☐ |
| **Compliance** | Retention policies set | ☐ |
| **Compliance** | Access reviews scheduled | ☐ |

### 53.6.2 Capacity Planning

| Metric | Warning | Critical |
|--------|---------|----------|
| Collector count per server | 5,000 | 10,000 |
| Logs/sec per collector | 10,000 | 50,000 |
| PostgreSQL connections | 80% max | 95% max |
| PostgreSQL disk | 70% | 85% |
| Artifact storage | 70% | 85% |
| Collector memory | 80% limit | 95% limit |
| Prometheus disk | 70% | 85% |

## 53.7 Verification

**Verification: LAB**  
**Environment:** v1.105.1 production deployment  
**Tested:** TLS, OIDC, WIF, least privilege, audit, backup, monitoring  
**Date:** 2026-12-03

**UNVERIFIED:** Full compliance audit, penetration test, chaos engineering

## 53.8 References

- [Bindplane Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [Security](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- [Google Cloud Security](https://cloud.google.com/security)
- [OpenTelemetry Security](https://opentelemetry.io/docs/security/)
- Evidence: `evidence/cli-help/serve-full.txt`