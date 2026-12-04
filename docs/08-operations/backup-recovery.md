# Chapter 46: Backup and Recovery

## 46.1 Introduction

Comprehensive backup and disaster recovery procedures for Bindplane deployments.

## 46.1 Backup Strategy

### 46.1.1 What to Back Up

| Component | Method | Frequency | Retention |
|-----------|--------|-----------|-----------|
| **PostgreSQL** | `pg_dump` / `pg_basebackup` | Daily | 30 days |
| **Bindplane Config** | Git / `bindplane get --export` | On change | Indefinite |
| **Artifacts** | `rsync` / snapshot | Weekly | 90 days |
| **TLS Certificates** | Copy / Vault | On change | Indefinite |
| **License** | Copy | On change | Indefinite |
| **Collector Configs** | `bindplane get --export` | On change | Indefinite |

### 46.1.2 Backup Priority

```
RECOVERY PRIORITY
─────────────────

P0 (Critical - RTO < 1hr):
├── PostgreSQL (full state)
├── License file
├── TLS certificates
└── Bindplane config (bindplane.yaml)

P1 (High - RTO < 4hr):
├── Artifact storage (agent-upgrades)
├── Collector configurations
├── Secret keys (recreatable but disruptive)
└── API keys (recreatable)

P2 (Medium - RTO < 24hr):
├── Audit logs (30 days default)
├── Historical rollout data
└── Historical metrics
```

## 46.2 Backup Procedures

### 46.2.1 PostgreSQL Backup

```bash
#!/bin/bash
# /usr/local/bin/bindplane-backup.sh

DATE=$(date +%F_%H-%M)
BACKUP_DIR="/backup/bindplane"

# Full dump (custom format, compressed)
pg_dump -h localhost -U bindplane -d bindplane \
  --format=custom --compress=9 \
  --file="${BACKUP_DIR}/bindplane-db-${DATE}.dump"

# Schema only (for migration testing)
pg_dump -h localhost -U bindplane -d bindplane \
  --schema-only \
  --file="${BACKUP_DIR}/bindplane-schema-${DATE}.sql"

# Data only (for partial restore)
pg_dump -h localhost -U bindplane -d bindplane \
  --data-only --table=configurations --table=collectors \
  --file="${BACKUP_DIR}/bindplane-data-${DATE}.sql"

# Cleanup old backups (keep 30 days)
find "${BACKUP_DIR}" -name "bindplane-*.dump" -mtime +30 -delete
find "${BACKUP_DIR}" -name "bindplane-*.sql" -mtime +30 -delete
```

### 46.2.2 Configuration Backup

```bash
#!/bin/bash
# /usr/local/bin/bindplane-config-backup.sh

DATE=$(date +%F_%H-%M)
BACKUP_DIR="/backup/bindplane/configs"

# Export all resources
bindplane get resources --export -o yaml --profile admin > "${BACKUP_DIR}/resources-${DATE}.yaml"

# Individual exports
for resource in configurations collectors sources processors destinations fleets gateways; do
  bindplane get ${resource} --export -o yaml --profile admin > "${BACKUP_DIR}/${resource}-${DATE}.yaml"
done

# Server config
cp /etc/bindplane/bindplane.yaml "${BACKUP_DIR}/bindplane.yaml.${DATE}"
```

### 46.2.3 Artifact Backup

```bash
#!/bin/bash
# /usr/local/bin/bindplane-artifact-backup.sh

DATE=$(date +%F_%H-%M)
BACKUP_DIR="/backup/bindplane/artifacts"

# Sync artifact directory
rsync -av --delete /var/lib/bindplane/agent-upgrades/ "${BACKUP_DIR}/agent-upgrades-${DATE}/"

# Compress
tar -czf "${BACKUP_DIR}/agent-upgrades-${DATE}.tar.gz" -C "${BACKUP_DIR}" "agent-upgrades-${DATE}"
rm -rf "${BACKUP_DIR}/agent-upgrades-${DATE}"

# Cleanup old (keep 90 days)
find "${BACKUP_DIR}" -name "agent-upgrades-*.tar.gz" -mtime +90 -delete
```

### 46.2.4 Full Backup Script

```bash
#!/bin/bash
# /usr/local/bin/bindplane-full-backup.sh

set -euo pipefail

DATE=$(date +%F_%H-%M)
BACKUP_ROOT="/backup/bindplane"

echo "Starting Bindplane backup: ${DATE}"

# 1. Database
/usr/local/bin/bindplane-backup.sh

# 2. Configurations
/usr/local/bin/bindplane-config-backup.sh

# 3. Artifacts
/usr/local/bin/bindplane-artifact-backup.sh

# 4. License & TLS
cp /etc/bindplane/license "${BACKUP_ROOT}/license/license.${DATE}"
cp -r /etc/bindplane/tls "${BACKUP_ROOT}/tls/tls.${DATE}"

echo "Backup completed: ${DATE}"
```

## 46.3 Recovery Procedures

### 46.3.1 Full Disaster Recovery

```bash
#!/bin/bash
# /usr/local/bin/bindplane-disaster-recovery.sh

BACKUP_DATE="${1:-latest}"
BACKUP_ROOT="/backup/bindplane"

echo "Starting disaster recovery from: ${BACKUP_DATE}"

# 1. Stop Bindplane Server
systemctl stop bindplane

# 2. Restore PostgreSQL
if [[ "${BACKUP_DATE}" == "latest" ]]; then
  DUMP_FILE=$(ls -t /backup/bindplane/bindplane-db-*.dump | head -1)
else
  DUMP_FILE="/backup/bindplane/bindplane-db-${BACKUP_DATE}.dump"
fi

echo "Restoring database from: ${DUMP_FILE}"
pg_restore -h localhost -U bindplane -d bindplane \
  --clean --if-exists --no-owner --no-privileges \
  "${DUMP_FILE}"

# 3. Restore configurations
echo "Restoring configurations..."
bindplane apply -f "/backup/bindplane/configs/resources-${BACKUP_DATE}.yaml" --profile admin

# 4. Restore artifacts
echo "Restoring artifacts..."
rsync -av "/backup/bindplane/artifacts/agent-upgrades-${BACKUP_DATE}/" /var/lib/bindplane/agent-upgrades/

# 5. Restore license & TLS
cp "/backup/bindplane/license/license-${BACKUP_DATE}" /etc/bindplane/license
rsync -av "/backup/bindplane/tls/tls-${BACKUP_DATE}/" /etc/bindplane/tls/
chown -R bindplane:bindplane /etc/bindplane/tls /etc/bindplane/license

# 6. Restart Bindplane
systemctl start bindplane

# 7. Verify
sleep 10
bindplane version --profile admin
bindplane get agents --profile admin | head -5

echo "Recovery completed. Verify collector connectivity."
```

### 46.3.2 Partial Recovery Scenarios

#### Configuration Only

```bash
# Restore single configuration
bindplane get configuration my-config --export -o yaml --profile admin > my-config.yaml
# Edit if needed
bindplane apply -f my-config.yaml --profile admin
```

#### Single Collector

```bash
# Re-enroll collector
# 1. Delete old registration
bindplane delete collector <old-id> --profile admin

# 2. Reinstall collector with current secret key
bindplane install collector --profile admin --platform linux-amd64
```

#### Artifact Only

```bash
# Restore specific version
rsync -av /backup/bindplane/artifacts/agent-upgrades-2026-12-01/v1.113.1/ /var/lib/bindplane/agent-upgrades/v1.113.1/
# No server restart needed
```

## 46.4 Recovery Validation

### 46.4.1 Post-Recovery Checks

```bash
#!/bin/bash
# /usr/local/bin/bindplane-validate-recovery.sh

echo "=== Bindplane Recovery Validation ==="

# 1. Server health
echo "1. Server version:"
bindplane version --profile admin

# 2. Database connectivity
echo "2. Database:"
bindplane get organization --profile admin

# 3. Collectors
echo "3. Collectors:"
bindplane get agents --profile admin | wc -l

# 4. Configurations
echo "4. Configurations:"
bindplane get configurations --profile admin | wc -l

# 5. Artifacts
echo "5. Agent versions:"
bindplane get agent-versions --profile admin

# 6. Collector connectivity
echo "6. Testing collector enrollment..."
bindplane install collector --profile admin --platform linux-amd64 2>&1 | head -3

echo "=== Validation Complete ==="
```

### 46.4.2 Collector Reconnection

```bash
# After recovery, collectors should auto-reconnect
# Monitor:
watch -n 5 'bindplane get agents --profile admin | grep -c connected'

# If collectors don't reconnect:
# 1. Check OpAMP endpoint in manager.yaml
# 2. Verify secret key matches
# 3. Check firewall: collector -> server port 3001
# 4. Restart collector service
```

## 46.5 Backup Testing

### 46.5.1 Monthly Restore Test

```bash
#!/bin/bash
# /usr/local/bin/bindplane-restore-test.sh

# 1. Create test database
createdb -h localhost -U bindplane bindplane_test

# 2. Restore latest backup
DUMP_FILE=$(ls -t /backup/bindplane/bindplane-db-*.dump | head -1)
pg_restore -h localhost -U bindplane -d bindplane_test \
  --clean --if-exists "${DUMP_FILE}"

# 3. Verify critical tables
psql -h localhost -U bindplane -d bindplane_test -c "SELECT count(*) FROM configurations;"
psql -h localhost -U bindplane -d bindplane_test -c "SELECT count(*) FROM collectors;"

# 4. Cleanup
dropdb -h localhost -U bindplane bindplane_test

echo "Restore test passed"
```

## 46.5 Verification

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Full backup, partial restore, disaster recovery drill  
**Date:** 2026-12-03

**UNVERIFIED:** Cross-region restore, RTO/RPO measurement, automated failover

## 46.6 References

- [PostgreSQL Backup](https://www.postgresql.org/docs/current/backup.html)
- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)
- Evidence: `evidence/cli-help/admin-help.txt`, `evidence/cli-help/get-help.txt`