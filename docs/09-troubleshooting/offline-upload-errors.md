# Chapter 50: Offline Upload Errors

## 50.1 Introduction

Offline artifact uploads have unique failure modes due to authentication restrictions, archive validation, and server-side extraction.

## 50.1 Upload Flow Recap

```
UPLOAD FLOW
───────────

CLI → Server: Multipart upload (HTTPS)
    │
    ├── 1. Auth Check
    │       └── 403 if wrong auth method
    │
    ├── 2. Stream to Disk
    │       └── 500 after ~120s if timeout
    │
    ├── 3. Extract & Validate
    │       └── Silent fail if manifest missing
    │
    └── 4. Register in PostgreSQL
            └── Version appears in get agent-versions
```

## 50.2 Error Categories

### 50.2.1 403 Forbidden (Immediate)

```bash
# Error: 403 Forbidden in ~86ms
# Cause: Wrong authentication method

# WRONG: Scoped API key
bindplane profile set upload --api-key bps_... --project prod
bindplane upload agent-upgrade ./artifacts.tar.gz --profile upload
# 403 - WriteOfflineAgentVersions is no-op for API keys!

# WRONG: Classic API key
bindplane upload agent-upgrade ./artifacts.tar.gz --profile classic-key
# 403 - May be blocked on write endpoints (v1.105.0+)

# CORRECT: Human basic-auth profile
bindplane profile set admin-human --remote-url https://bp.internal \
  --username admin --password 'secret' --project production
bindplane upload agent-upgrade ./artifacts.tar.gz --profile admin-human
# 200 OK
```

**Root Cause:** v1.105.0 docs state `WriteOfflineAgentVersions` "currently unlocks no operation" for API keys. Only human basic-auth works.

### 50.2.2 500 Internal Server Error (After ~120s)

```bash
# Error: 500 after ~120 seconds
# Cause: Extraction timeout

# Diagnostics:
1. Check archive integrity:
   tar -tzf ./artifacts.tar.gz
   # Should list all files without error

2. Check disk space:
   df -h /var/lib/bindplane
   df -h /tmp

3. Check server logs:
   journalctl -u bindplane -f
   # Look for: "extract", "archive", "timeout"

4. Check archive size:
   ls -lh artifacts.tar.gz
   # Large archives (>1GB) may timeout

5. Try smaller archive or increase timeout
```

### 50.2.3 Upload Succeeds But Version Not Listed

```bash
# Upload returns 200 OK
# But: bindplane get agent-versions shows no new version

# Diagnostics:
1. Check archive structure:
   tar -tzf artifacts.tar.gz
   # Must contain:
   # manifest.json
   # linux_amd64/
   # windows_amd64/
   # (or other platforms)

2. Check manifest.json:
   tar -xzf artifacts.tar.gz manifest.json -O | jq .
   # Must have: version, platforms[], release_date

3. Check server logs:
   journalctl -u bindplane -f | grep -i "agent.version\|upload\|extract"

4. Check PostgreSQL:
   psql -h localhost -U bindplane -d bindplane -c "SELECT * FROM agent_versions ORDER BY created_at DESC LIMIT 5;"
```

### 50.2.4 Windows Installer Fails After Upload

```bash
# Upload succeeds, version listed
# But Windows collector install fails

# Diagnostics:
1. Check archive contains Windows packages:
   tar -tzf artifacts.tar.gz | grep windows
   # Must have:
   # windows_amd64/observiq-otel-collector_X.Y.Z_amd64.msi
   # windows_amd64/install.ps1
   # windows_amd64/upgrade.tar.gz (optional)

2. Check MSI validity:
   # Download from server and test install
   curl -O https://bindplane.internal/agent/versions/1.113.1/windows_amd64/observiq-otel-collector_1.113.1_amd64.msi
   msiexec /i observiq-otel-collector.msi /qn /l*v test.log

3. Check install.ps1:
   # Download and inspect
   curl -O https://bindplane.internal/agent/versions/1.113.1/windows_amd64/install.ps1
```

### 50.2.5 Partial Platform Upload

```bash
# Only need Linux, but upload full archive
# Or: Only have Windows package

# Current behavior: Server expects manifest.json with all platforms listed
# If platform missing from archive but in manifest → validation fail

# Workaround: Include dummy packages for unused platforms
# Or: Upload complete multi-platform archive
```

## 50.3 Diagnostic Commands

### 50.3.1 Pre-Upload Validation

```bash
#!/bin/bash
# validate-artifact.sh

ARCHIVE="$1"

echo "=== Validating $ARCHIVE ==="

# 1. Check file exists
[[ -f "$ARCHIVE" ]] || { echo "FAIL: File not found"; exit 1; }

# 2. Check archive integrity
tar -tzf "$ARCHIVE" > /dev/null || { echo "FAIL: Corrupt archive"; exit 1; }

# 3. Check manifest
tar -xzf "$ARCHIVE" manifest.json -O | jq . > /dev/null || { echo "FAIL: Invalid manifest.json"; exit 1; }

# 4. Check required platforms
tar -tzf "$ARCHIVE" | grep -q "manifest.json" || { echo "FAIL: No manifest.json"; exit 1; }
tar -tzf "$ARCHIVE" | grep -q "linux_amd64/" || echo "WARN: No linux_amd64"
tar -tzf "$ARCHIVE" | grep -q "windows_amd64/" || echo "WARN: No windows_amd64"

# 5. Check package types
tar -tzf "$ARCHIVE" | grep -q "\.deb$" || echo "WARN: No .deb packages"
tar -tzf "$ARCHIVE" | grep -q "\.rpm$" || echo "WARN: No .rpm packages"
tar -tzf "$ARCHIVE" | grep -q "\.msi$" || echo "WARN: No .msi packages"

echo "=== Validation Complete ==="
```

### 50.3.2 Server-Side Logs

```bash
# Real-time upload monitoring
journalctl -u bindplane -f | grep -i "upload\|artifact\|extract\|agent.version"

# Post-upload investigation
journalctl -u bindplane --since "1 hour ago" | grep -i "upload\|agent.version"
```

### 50.3.3 Database Verification

```bash
# Check registered versions
psql -h localhost -U bindplane -d bindplane -c "
SELECT version, platforms, status, created_at 
FROM agent_versions 
ORDER BY created_at DESC 
LIMIT 10;
"

# Check specific version
psql -h localhost -U bindplane -d bindplane -c "
SELECT * FROM agent_versions WHERE version = '1.113.1';
"
```

## 50.4 Version-Specific Notes

### 50.4.1 v1.105.0 Changes

- Windows package selection changed
- Scoped keys enabled by default
- `WriteOfflineAgentVersions` no-op for API keys
- Verify your archive matches v1.105.0 expectations

### 50.4.2 Archive Structure Evolution

```
v1.113.1 structure:
manifest.json
linux_amd64/*.deb, *.rpm, install.sh
linux_arm64/*.deb, *.rpm, install.sh
windows_amd64/*.msi, install.ps1, upgrade.tar.gz
windows_arm64/*.msi, install.ps1, upgrade.tar.gz
```

## 50.5 Verification

**Verification: LAB**  
**Environment:** v1.105.1 offline mode  
**Tested:** Upload with basic auth, archive validation, extraction timeout, Windows install  
**Date:** 2026-12-03

**UNVERIFIED:** Partial platform uploads, signature verification, automated retry

## 50.6 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Upload API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version)
- [v1.105.0 Release Notes](https://docs.bindplane.com/changelog/nov-2026/readme)
- Evidence: `evidence/cli-help/upload-help.txt`, `evidence/cli-help/serve-full.txt`