# Chapter 40: Package Hosting and Upgrades

## 40.1 Introduction

This chapter covers the complete upgrade process for collectors in offline environments, from artifact upload to collector binary upgrade.

## 40.1 Upgrade Flow

```
COLLECTOR UPGRADE FLOW
──────────────────────

1. ADMIN: Upload new version artifacts
   bindplane upload agent-upgrade ./v1.113.1-artifacts.tar.gz --profile admin-human

2. SERVER: Validate, extract, register version
   → Version appears in `get agent-versions`

3. ADMIN: Select collectors to upgrade
   bindplane get agents --profile admin

4. ADMIN: Initiate upgrade
   bindplane update agent <id> --version 1.113.1 --profile admin

5. SERVER: Send PackageOffer via OpAMP
   → Collector receives offer with download URL

6. COLLECTOR: Download package from server
   → Verify checksum → Install → Restart

7. COLLECTOR: Reconnect OpAMP
   → Report new version

8. ADMIN: Verify upgrade
   bindplane get agents --profile admin
```

## 40.2 Upload Process Detail

### 40.2.1 Upload Requirements

| Requirement | Detail |
|-------------|--------|
| **Auth** | Human basic-auth profile (scoped keys fail) |
| **Permission** | Project Admin |
| **Archive** | Valid manifest.json + platform dirs |
| **Disk** | ~500MB per version per platform |
| **Timeout** | ~120s extraction |

### 40.2.2 Upload Command

```bash
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile admin-human
```

### 40.2.3 Server-Side Processing

```
SERVER UPLOAD PROCESS
─────────────────────

1. Receive multipart upload
2. Stream to temp file
3. Extract archive
   - Validate manifest.json
   - Verify platform directories
4. Move to agent-upgrades-folder
   /var/lib/bindplane/agent-upgrades/v1.113.1/
5. Register in PostgreSQL
   INSERT INTO agent_versions...
6. Update available-components cache
```

## 40.3 Version Management

### 40.3.1 List Versions

```bash
bindplane get agent-versions --profile admin

# Output:
# VERSION    PLATFORMS                    UPLOADED_AT          STATUS
# 1.113.1    linux_amd64, windows_amd64   2026-12-01 10:00     ready
# 1.112.0    linux_amd64                  2026-11-15 14:30     ready
```

### 40.3.2 Delete Version

```bash
# After all collectors upgraded
bindplane delete agent-version 1.112.0 --profile admin
```

### 40.3.3 Available Components

```bash
bindplane get available-components --profile admin

# Shows which processors/exporters available in each version
```

## 40.4 Collector Upgrade

### 40.4.1 Upgrade Command

```bash
# Single collector
bindplane update agent <agent-id> --version 1.113.1 --profile admin

# Multiple collectors (script)
bindplane get agents --profile admin -o json | \
  jq -r '.[] | select(.version != "1.113.1") | .id' | \
  xargs -I {} bindplane update agent {} --version 1.113.1 --profile admin
```

### 40.4.2 Upgrade Process (Collector Side)

```
COLLECTOR UPGRADE PROCESS
─────────────────────────

1. Receive PackageOffer via OpAMP
   {
     "packages": [{
       "name": "observiq-otel-collector",
       "version": "1.113.1",
       "download_url": "https://bindplane.internal/agent/versions/1.113.1/linux_amd64/observiq-otel-collector_1.113.1_amd64.deb"
     }]
   }

2. Download package from URL
   - Verify checksum (from manifest)
   - Save to temp location

3. Install package
   - Stop current service
   - dpkg -i / rpm -i / msiexec /i
   - Start new service

4. Reconnect OpAMP
   - Send AgentIdentification
   - Report new version in AgentDescription

5. Send PackageStatus updates
   - downloading → installing → success
```

### 40.4.3 Package Offer Configuration

```yaml
# Server config for package hosting
agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "0"  # Offline: disable auto-sync
```

### 40.4.4 Collector Download Auth

```yaml
# Collector downloads from server package hosting endpoint
# Authentication: None by default (server serves files)
# Can configure basic auth if needed
```

## 40.5 Upgrade Strategies

### 40.5.1 Rolling Upgrade

```bash
# Upgrade in batches
bindplane get agents --profile admin -o json | \
  jq -r '.[] | select(.version != "1.113.1") | .id' | \
  split -l 10 - batch_

for batch in batch_*; do
  xargs -I {} bindplane update agent {} --version 1.113.1 --profile admin < $batch
  sleep 60  # Wait for batch to complete
done
```

### 40.5.2 Canary Upgrade

```bash
# Upgrade 1-2 collectors first
bindplane update agent canary-1 --version 1.113.1 --profile admin
bindplane update agent canary-2 --version 1.113.1 --profile admin

# Monitor for 1 hour
# Then proceed with rest
```

### 40.5.3 Maintenance Window

```bash
# Schedule during low-traffic period
# Notify stakeholders
# Have rollback plan ready
```

## 40.6 Rollback

```bash
# If upgrade fails, downgrade to previous version
bindplane update agent <agent-id> --version 1.112.0 --profile admin

# Collector will download old version and restart
```

## 40.6 Verification

```bash
# Check all collectors upgraded
bindplane get agents --profile admin | grep -v "1.113.1"

# Check version distribution
bindplane get agents --profile admin -o json | \
  jq -r '.[].version' | sort | uniq -c
```

## 40.7 Failure Scenarios

| Scenario | Cause | Resolution |
|----------|-------|------------|
| Upload 403 | Scoped key used | Use human basic-auth profile |
| Upload 500 (120s) | Extraction timeout | Check disk, archive integrity |
| Version not registered | Manifest invalid | Verify manifest.json |
| Collector download fails | URL inaccessible | Check server hosting, firewall |
| Install fails | Package corrupt | Re-upload, verify checksums |
| Collector won't restart | Config incompatible | Check config compatibility |

## 40.8 Verification

**Verification: LAB**  
**Environment:** v1.105.1 offline, collector v1.112.0 → v1.113.1  
**Tested:** Artifact upload, version registration, collector upgrade, rollback  
**Date:** 2026-12-03

**UNVERIFIED:** Partial platform uploads, Windows upgrade via MSI, HA upgrade coordination

## 40.9 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Upload API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version)
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/upload-help.txt`, `evidence/cli-help/update-help.txt`