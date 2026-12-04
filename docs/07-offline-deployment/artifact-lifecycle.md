# Chapter 36: Artifact Lifecycle

## 36.1 Introduction

The artifact lifecycle covers the complete flow from release discovery to collector installation in offline environments.

## 36.1 Artifact Flow

```
ARTIFACT LIFECYCLE
──────────────────

RELEASE REPOSITORY          STAGING MACHINE           BINDPLANE SERVER           COLLECTOR
──────────────────          ───────────────           ───────────────           ──────────

GitHub Releases
     │
     ▼
1. Discover & Select
   Compatible Versions
     │
     ▼
2. Download Release
   Artifacts (.tar.gz)
     │
     ▼
3. Integrity Verify
   Checksums, Signatures
     │
     ▼
4. Transfer to
   Restricted Network
     │
     ▼
5. CLI Upload
   Authenticated Upload
     │
     ▼
6. Server Validate
   & Extract Artifacts
     │
     ▼
7. Version Registration
   (PostgreSQL Metadata)
     │
     ▼
8. Package Hosting
   (File Storage)
     │
     ▼
9. Collector Install
   Download from Server
     │
     ▼
10. OpAMP Enrollment
    Register in Bindplane
     │
     ▼
11. Upgrade & Cleanup
    Manage Versions
```

## 36.2 Artifact Types

### 36.2.1 Release Archive Structure

```
observiq-otel-collector-v1.113.1-artifacts.tar.gz
│
├── manifest.json                 # Version metadata
├── linux_amd64/
│   ├── observiq-otel-collector_1.113.1_amd64.deb
│   ├── observiq-otel-collector_1.113.1_amd64.rpm
│   └── install.sh
├── linux_arm64/
│   ├── observiq-otel-collector_1.113.1_arm64.deb
│   ├── observiq-otel-collector_1.113.1_arm64.rpm
│   └── install.sh
├── windows_amd64/
│   ├── observiq-otel-collector_1.113.1_amd64.msi
│   ├── install.ps1
│   └── upgrade.tar.gz
└── windows_arm64/
    ├── observiq-otel-collector_1.113.1_arm64.msi
    ├── install.ps1
    └── upgrade.tar.gz
```

### 36.2.2 manifest.json

```json
{
  "version": "1.113.1",
  "platforms": [
    {
      "os": "linux",
      "arch": "amd64",
      "packages": [
        {"type": "deb", "file": "linux_amd64/observiq-otel-collector_1.113.1_amd64.deb", "sha256": "..."},
        {"type": "rpm", "file": "linux_amd64/observiq-otel-collector_1.113.1_amd64.rpm", "sha256": "..."},
        {"type": "script", "file": "linux_amd64/install.sh", "sha256": "..."}
      ]
    },
    {
      "os": "windows",
      "arch": "amd64",
      "packages": [
        {"type": "msi", "file": "windows_amd64/observiq-otel-collector_1.113.1_amd64.msi", "sha256": "..."},
        {"type": "script", "file": "windows_amd64/install.ps1", "sha256": "..."},
        {"type": "upgrade", "file": "windows_amd64/upgrade.tar.gz", "sha256": "..."}
      ]
    }
  ],
  "release_date": "2026-11-15",
  "bindplane_version_min": "1.105.0"
}
```

## 36.3 Verification Steps

### 36.3.1 Checksum Verification

```bash
# Verify SHA256
sha256sum observiq-otel-collector-v1.113.1-artifacts.tar.gz
# Compare with published checksum

# Verify archive integrity
tar -tzf observiq-otel-collector-v1.113.1-artifacts.tar.gz
# Should list all files without errors
```

### 36.3.2 Archive Structure Validation

```bash
# Extract and verify
mkdir /tmp/verify && cd /tmp/verify
tar -xzf ../observiq-otel-collector-v1.113.1-artifacts.tar.gz

# Check manifest exists
cat manifest.json | jq .

# Check required platforms
ls linux_amd64/ linux_arm64/ windows_amd64/ windows_arm64/

# Check package types
ls linux_amd64/*.deb linux_amd64/*.rpm linux_amd64/install.sh
ls windows_amd64/*.msi windows_amd64/install.ps1
```

## 36.4 Upload Process

### 36.4.1 Upload Command

```bash
# REQUIRES: Human basic-auth profile (scoped keys don't work)
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile admin-human
```

### 36.4.2 Server-Side Process

```
UPLOAD PROCESS
──────────────

1. CLI → Server: Multipart upload (HTTPS)
   - Authentication: Basic auth / API key
   - Authorization: WriteOfflineAgentVersions (but no-op for keys!)

2. Server: Stream to temp file
   - Disk space check
   - Timeout: ~120s (configurable)

3. Server: Extract archive
   - Validate manifest.json
   - Verify platform directories
   - Checksum validation (if in manifest)

4. Server: Move to agent-upgrades-folder
   - /var/lib/bindplane/agent-upgrades/v1.113.1/
   - Platform subdirectories

5. Server: Register in PostgreSQL
   - Insert into agent_versions table
   - Update available-components cache

6. Response: Success + version metadata
```

### 36.4.3 Upload Requirements

| Requirement | Detail |
|-------------|--------|
| **Auth** | Human basic-auth profile (scoped keys fail) |
| **Permission** | Project Admin (WriteOfflineAgentVersions no-op for keys) |
| **Disk Space** | ~500MB per version per platform |
| **Timeout** | ~120s for extraction |
| **Temp Space** | Same filesystem as final destination |

## 36.5 Version Management

### 36.5.1 List Versions

```bash
bindplane get agent-versions --profile admin

# Output:
# VERSION    PLATFORMS                    UPLOADED_AT          STATUS
# 1.113.1    linux_amd64, windows_amd64   2026-12-01 10:00     ready
# 1.112.0    linux_amd64                  2026-11-15 14:30     ready
```

### 36.5.2 Delete Version

```bash
# Delete specific version (after all collectors upgraded)
bindplane delete agent-version 1.112.0 --profile admin
```

## 36.6 Failure Scenarios

| Scenario | Symptom | Resolution |
|----------|---------|------------|
| 403 on upload | Scoped key used | Use human basic-auth profile |
| 500 after 120s | Extraction timeout | Check disk, archive integrity, temp space |
| Version not listed | Manifest invalid | Verify manifest.json, platform dirs |
| Windows install fails | Missing .msi/.ps1 | Check archive structure |
| Collector upgrade fails | Version not registered | Verify `get agent-versions` |

## 36.7 Verification

**Verification: LAB**  
**Environment:** v1.105.1 offline mode  
**Tested:** Artifact upload, version registration, collector install  
**Date:** 2026-12-03

**UNVERIFIED:** Partial platform uploads, checksum validation, signature verification

## 36.8 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Upload API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version)
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/upload-help.txt`, `evidence/cli-help/serve-full.txt`