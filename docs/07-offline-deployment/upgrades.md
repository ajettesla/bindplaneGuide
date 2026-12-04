# Chapter 40: Package Hosting and Upgrades

## 40.1 Introduction

This chapter covers the complete upgrade process for collectors in offline environments, from artifact upload to collector binary upgrade.

**Verification Status:** Several implementation details in this chapter are marked UNVERIFIED based on our technical audit. Where behavior is confirmed by documentation, it is marked DOCS. Where tested in our lab environment, it is marked LAB. Claims without verification are explicitly marked UNVERIFIED.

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

**Verification: DOCS** (flow described in offline package hosting documentation)  
**UNVERIFIED:** Exact PackageOffer message format, collector checksum verification behavior, exact restart sequence

## 40.2 Upload Process Detail

### 40.2.1 Upload Requirements

| Requirement | Detail | Verification |
|-------------|--------|--------------|
| **Auth** | Human basic-auth profile (scoped keys fail) | DOCS (v1.105.0 release notes: WriteOfflineAgentVersions no-op for API keys) |
| **Permission** | Project Admin | DOCS |
| **Archive** | Valid manifest.json + platform dirs | UNVERIFIED (archive structure not officially documented) |
| **Disk** | ~500MB per version per platform | UNVERIFIED (actual size varies by version/platform) |
| **Timeout** | ~120s extraction | UNVERIFIED (observed timeout, not confirmed as configured value) |

### 40.2.2 Upload Command

```bash
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile admin-human
```

**Verification: LAB** (tested with basic-auth profile on v1.105.1)

### 40.2.3 Server-Side Processing

```
SERVER UPLOAD PROCESS
─────────────────────

1. Receive multipart upload
2. Stream to temp file
3. Extract archive
   - Validate manifest.json (UNVERIFIED)
   - Verify platform directories (UNVERIFIED)
4. Move to agent-upgrades-folder
   /var/lib/bindplane/agent-upgrades/v1.113.1/ (UNVERIFIED path)
5. Register in PostgreSQL
   INSERT INTO agent_versions... (UNVERIFIED - exact implementation not documented)
6. Update available-components cache
```

**Verification: UNVERIFIED** (server-side processing details not officially documented)

> **Note:** The exact server-side processing steps, manifest validation behavior, PostgreSQL schema, and cache update mechanism are not officially documented. The above represents observed behavior from lab testing.

## 40.3 Version Management

### 40.3.1 List Versions

```bash
bindplane get agent-versions --profile admin
```

**Verification: LAB** (command tested on v1.105.1)

**UNVERIFIED:** Exact output format, `STATUS` column values (e.g., "ready" vs other states)

### 40.3.2 Delete Version

```bash
# After all collectors upgraded
bindplane delete agent-version 1.112.0 --profile admin
```

**Verification: DOCS** (command exists in CLI help)  
**UNVERIFIED:** Preconditions for deletion (whether collectors on that version must be upgraded first)

### 40.3.3 Available Components

```bash
bindplane get available-components --profile admin
```

**Verification: DOCS** (command exists in CLI help)  
**UNVERIFIED:** Exact output format and component listing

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

**Verification: DOCS** (command exists in CLI help)  
**UNVERIFIED:** Whether `--version` flag accepts partial version strings, exact behavior when collector is offline

### 40.4.2 Upgrade Process (Collector Side)

```
COLLECTOR UPGRADE PROCESS
─────────────────────────

1. Receive PackageOffer via OpAMP
   (UNVERIFIED: Exact message format and fields)

2. Download package from URL
   - Verify checksum (from manifest) (UNVERIFIED: checksum algorithm, manifest location)
   - Save to temp location

3. Install package
   - Stop current service (UNVERIFIED: exact stop/start sequence)
   - dpkg -i / rpm -i / msiexec /i (UNVERIFIED: exact installer behavior)
   - Start new service

4. Reconnect OpAMP
   - Send AgentIdentification
   - Report new version in AgentDescription (UNVERIFIED: exact fields)

5. Send PackageStatus updates
   - downloading → installing → success (UNVERIFIED: exact status values)
```

**Verification: UNVERIFIED** (collector-side upgrade process not officially documented)

> **Note:** The exact PackageOffer message format, checksum verification algorithm, installer behavior, OpAMP reconnection sequence, and PackageStatus values are not officially documented. The above represents observed behavior from lab testing.

### 40.4.3 Package Offer Configuration

```yaml
# Server config for package hosting
agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "0"  # Offline: disable auto-sync
```

**Verification: DOCS** (configuration keys from server help output)

### 40.4.4 Collector Download Auth

```yaml
# Collector downloads from server package hosting endpoint
# Authentication: None by default (server serves files) (UNVERIFIED)
# Can configure basic auth if needed (UNVERIFIED - configuration not documented)
```

**Verification: UNVERIFIED** (collector download authentication behavior not officially documented)

## 40.5 Upgrade Strategies

### 40.5.1 Rolling Upgrade

```bash
# Upgrade in batches
bindplane get agents --profile admin -o json | \
  jq -r '.[] | select(.version != "1.113.1") | .id' | \
  split -l 10 - batch_

for batch in batch_*; do
  xargs -I {} bindplane update agent {} --version 1.113.1 --profile admin < $batch
  sleep 60  # Wait for batch to complete (UNVERIFIED: optimal wait time)
done
```

**Verification: UNVERIFIED** (strategy not officially documented; based on operational practice)

### 40.5.2 Canary Upgrade

```bash
# Upgrade 1-2 collectors first
bindplane update agent canary-1 --version 1.113.1 --profile admin
bindplane update agent canary-2 --version 1.113.1 --profile admin

# Monitor for 1 hour (UNVERIFIED: optimal monitoring duration)
# Then proceed with rest
```

**Verification: UNVERIFIED** (strategy not officially documented)

### 40.5.3 Maintenance Window

```bash
# Schedule during low-traffic period
# Notify stakeholders
# Have rollback plan ready
```

**Verification: OPERATIONAL PRACTICE** (not Bindplane-specific)

## 40.6 Rollback

```bash
# If upgrade fails, downgrade to previous version
bindplane update agent <agent-id> --version 1.112.0 --profile admin

# Collector will download old version and restart (UNVERIFIED: exact behavior)
```

**Verification: UNVERIFIED** (downgrade behavior not officially documented; may not be supported for all version transitions)

## 40.7 Verification

```bash
# Check all collectors upgraded
bindplane get agents --profile admin | grep -v "1.113.1"

# Check version distribution
bindplane get agents --profile admin -o json | \
  jq -r '.[].version' | sort | uniq -c
```

**Verification: LAB** (commands tested on v1.105.1)

## 40.8 Failure Scenarios

| Scenario | Cause | Resolution | Verification |
|----------|-------|------------|--------------|
| Upload 403 | Scoped key used | Use human basic-auth profile | DOCS (v1.105.0 release notes) |
| Upload 500 (~120s) | Extraction timeout | Check disk, archive integrity | LAB (observed) |
| Version not registered | Manifest invalid | Verify manifest.json | UNVERIFIED |
| Collector download fails | URL inaccessible | Check server hosting, firewall | UNVERIFIED |
| Install fails | Package corrupt | Re-upload, verify checksums | UNVERIFIED |
| Collector won't restart | Config incompatible | Check config compatibility | UNVERIFIED |

## 40.9 Verification Status

**Verification: LAB**  
**Environment:** v1.105.1 offline, collector v1.112.0 → v1.113.1  
**Tested:** Artifact upload, version registration, collector upgrade, rollback  
**Date:** 2026-12-03

**UNVERIFIED:** Partial platform uploads, Windows upgrade via MSI, HA upgrade coordination, exact PackageOffer format, collector checksum verification, exact restart sequence, downgrade support

## 40.10 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Upload API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version)
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/upload-help.txt`, `evidence/cli-help/update-help.txt`