# Chapter 45: Maintenance

## 45.1 Introduction

Regular maintenance ensures Bindplane reliability, performance, and security.

## 45.1 Maintenance Schedule

| Frequency | Task | Command/Action |
|-----------|------|----------------|
| **Daily** | Check server health | `bindplane version --profile admin` |
| **Daily** | Check collector connectivity | `bindplane get agents --profile admin` |
| **Daily** | Monitor rollout status | `bindplane rollout status <config> --profile admin` |
| **Daily** | Check disk space | `df -h /var/lib/bindplane` |
| **Weekly** | Database vacuum | `bindplane admin vacuum-analyze --profile admin` |
| **Weekly** | Check PostgreSQL stats | `pg_stat_activity`, `pg_stat_replication` |
| **Weekly** | Review audit logs | `bindplane get audit-events --profile admin` |
| **Weekly** | Check certificate expiry | `openssl x509 -in cert.crt -noout -dates` |
| **Monthly** | Rotate API keys | UI: Project Settings → API Keys |
| **Monthly** | Rotate collector secret keys | `bindplane secret add/rename/delete` |
| **Monthly** | Update collector versions | `bindplane sync agent-version` / `upload` |
| **Monthly** | Test backup restore | Restore to staging |
| **Quarterly** | Rotate TLS certificates | Replace certs, reload server |
| **Quarterly** | Review user access | `bindplane get users --profile admin` |
| **Quarterly** | Disaster recovery drill | Full restore test |

## 45.2 Database Maintenance

### 45.2.1 Vacuum & Analyze

```bash
# Check vacuum stats
bindplane admin vacuum-stats --profile admin

# Manual vacuum (run during low traffic)
bindplane admin vacuum-analyze --profile admin

# Autovacuum should be ON in PostgreSQL
# Verify: SELECT * FROM pg_stat_database WHERE datname='bindplane';
```

### 45.2.2 Index Maintenance

```sql
-- Find unused indexes
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND schemaname = 'public';

-- Check table bloat
SELECT schemaname, tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### 45.2.3 Connection Pool Tuning

```yaml
# bindplane.yaml
postgres:
  max-connections: 100
  max-idle-connections: 50
  max-idle-time: "1m"
  max-lifetime: "6h"
  statement-timeout: "1m"
```

## 45.3 Certificate Management

### 45.3.1 Certificate Inventory

```bash
# Check all certificates
find /etc/bindplane -name "*.crt" -o -name "*.pem" | xargs -I {} sh -c 'echo "=== {} ==="; openssl x509 -in {} -noout -subject -dates'

# Check expiry
for cert in /etc/bindplane/tls/*.crt; do
  echo "=== $cert ==="
  openssl x509 -in "$cert" -noout -subject -dates
done
```

### 45.3.2 Certificate Renewal

```bash
# 1. Generate new certificate (Let's Encrypt, internal CA, etc.)
# 2. Replace files
sudo cp new-server.crt /etc/bindplane/tls/server.crt
sudo cp new-server.key /etc/bindplane/tls/server.key
sudo cp new-ca.crt /etc/bindplane/tls/ca.crt

# 3. Set permissions
sudo chown bindplane:bindplane /etc/bindplane/tls/*
sudo chmod 644 /etc/bindplane/tls/*.crt
sudo chmod 600 /etc/bindplane/tls/*.key

# 4. Reload server (graceful)
sudo systemctl reload bindplane

# 5. Verify
openssl s_client -connect bindplane.internal:3001 -CAfile /etc/bindplane/tls/ca.crt
```

### 45.3.3 Collector Certificate Update

```bash
# For collectors using mTLS to gateway
# 1. Update gateway cert
# 2. Distribute new CA to collectors
# 3. Restart collectors (rolling)
```

## 45.4 Secret Rotation

### 45.4.1 API Key Rotation

```bash
# 1. Create new scoped key in UI
# 2. Update all automation
# 3. Verify all systems
# 4. Revoke old key in UI
```

### 45.4.2 Collector Secret Key Rotation

```bash
# 1. Add new key
bindplane secret add --name rotation-2026-Q4 --profile admin

# 2. Set as default
bindplane secret default rotation-2026-Q4 --profile admin

# 3. Update collectors (rolling)
# Option A: Reinstall with new key
# Option B: Update manager.yaml and restart

# 4. Verify all reconnected
bindplane get agents --profile admin

# 5. Delete old key
bindplane secret delete old-key --profile admin
```

### 45.4.3 Database Password Rotation

```bash
# 1. Change PostgreSQL password
psql -h localhost -U postgres -d bindplane -c "ALTER USER bindplane PASSWORD 'newpass';"

# 2. Update bindplane.yaml
# 3. Restart server
systemctl restart bindplane

# 5. Verify
bindplane version --profile admin
```

## 45.5 Log Rotation

### 45.5.1 Bindplane Server Logs

```yaml
# bindplane.yaml
logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"
```

```bash
# logrotate config
cat > /etc/logrotate.d/bindplane <<'EOF'
/var/log/bindplane/bindplane.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 640 bindplane bindplane
    sharedscripts
    postrotate
        systemctl reload bindplane > /dev/null 2>&1 || true
    endscript
}
EOF
```

### 45.5.2 Collector Logs

```yaml
# Collector config
service:
  telemetry:
    logs:
      level: info
```

```bash
# Linux logrotate
cat > /etc/logrotate.d/otelcol <<'EOF'
/var/log/otelcol/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 640 otelcol otelcol
    sharedscripts
    postrotate
        systemctl reload otelcol-contrib > /dev/null 2>&1 || true
    endscript
}
EOF
```

## 45.6 Artifact Cleanup

### 45.6.1 Old Collector Versions

```bash
# List versions
bindplane get agent-versions --profile admin

# Delete old versions (after confirming no collectors use them)
bindplane delete agent-version 1.110.0 --profile admin
```

### 45.6.2 Audit Log Cleanup

```bash
# Configured via server config
auditTrailRetentionDays: 30  # Default

# Manual cleanup (if needed)
# Connect to PostgreSQL and delete old audit_events
```

## 45.7 Verification

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Vacuum, certificate renewal, secret rotation, log rotation  
**Date:** 2026-12-03

**UNVERIFIED:** Automated certificate renewal (cert-manager), large-scale secret rotation

## 45.8 References

- [PostgreSQL Maintenance](https://www.postgresql.org/docs/current/maintenance.html)
- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)
- Evidence: `evidence/cli-help/admin-help.txt`, `evidence/cli-help/secret-help.txt`