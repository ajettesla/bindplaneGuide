# Chapter 16: API Keys

## 16.1 Introduction

Bindplane supports two types of API keys for programmatic access: **Classic API Keys** (legacy) and **Scoped API Keys** (v1.105.0+). Understanding the differences is critical for secure automation.

## 16.2 Classic API Keys

### 16.2.1 Characteristics

| Property | Description |
|----------|-------------|
| **Format** | Random string (not prefixed) |
| **Project Scope** | Embedded in key at creation time |
| **Permissions** | Inherits creator's project role at creation |
| **Expiration** | None (unless manually revoked) |
| **Creator** | Project Admin via UI/API |
| **Visibility** | Project Settings → API Keys |

### 16.2.2 Creation

**UI:** Project Settings → API Keys → Create → Classic  
**CLI:** Not directly creatable via CLI (use UI or API)

### 16.2.3 Usage

```bash
# Profile with classic key
bindplane profile set legacy-auto \
  --remote-url https://bp.example.com \
  --api-key <classic-key>

# Or inline
bindplane get agents --api-key <classic-key> --remote-url https://bp.example.com
```

**Header sent:** `X-Bindplane-Api-Key: <classic-key>`

### 16.2.4 Limitations (v1.105.0+)

| Limitation | Impact |
|-------------|--------|
| No explicit permissions | Inherits creator's role at creation time |
| No TTL | Never expires unless revoked |
| Single project | Cannot span multiple projects |
| Write operations may be blocked | v1.105.0+ may restrict classic keys from write endpoints |
| Cannot create org-scoped keys | Project-scoped only |

## 16.3 Scoped API Keys (v1.105.0+)

### 16.3.1 Characteristics

| Property | Description |
|----------|-------------|
| **Format** | `bps_<base64>` |
| **Project Scope** | Explicit list (project-scoped) or all org projects (org-scoped) |
| **Permissions** | Explicit permission list (not inherited) |
| **Expiration** | Configurable TTL |
| **Creator** | Project Admin (project) or Org Admin (org) |
| **Visibility** | Project/Org Settings → API Keys |

### 16.3.2 Creation

**UI:** Project/Org Settings → API Keys → Create → Scoped → Select permissions

**Required selections:**
1. **Scope:** Project or Organization
2. **Projects:** Specific projects (project-scoped) or all (org-scoped)
3. **Permissions:** Checklist of explicit permissions
4. **TTL:** Expiration date

### 16.3.3 Permission Categories

```
CONFIGURATIONS
├── ReadConfigurations
├── WriteConfigurations
├── DeleteConfigurations
└── ReadConfigurationRevisions

ROLLOUTS
├── ReadRollouts
├── WriteRollouts
└── DeleteRollouts

COLLECTORS (AGENTS)
├── ReadAgents
├── WriteAgents
├── DeleteAgents
├── ReadAgentVersions
├── WriteAgentVersions
└── ReadAvailableComponents

PROJECT & ORG
├── ReadProjects
├── WriteProjects
├── ReadOrganizations
└── WriteOrganizations

TELEMETRY
├── ReadBindplaneTelemetry
└── ReadCollectorTelemetry
```

### 16.3.4 Usage

```bash
# Profile with scoped key
bindplane profile set automation \
  --remote-url https://bp.example.com \
  --api-key bps_abc123... \
  --project production

# Inline (requires --project for scoped keys)
bindplane get agents \
  --api-key bps_abc123... \
  --remote-url https://bp.example.com \
  --project production
```

**Headers sent (BOTH REQUIRED):**
```
X-Bindplane-Api-Key: bps_abc123...
X-Bindplane-Account-ID: production
```

### 16.3.5 Org-Scoped Keys

```bash
# Created by Org Admin in Organization Settings
# Can access multiple projects

# Usage REQUIRES --project per request
bindplane get collectors --profile org-key --project production
bindplane get collectors --profile org-key --project staging
```

**Headers:**
```
X-Bindplane-Api-Key: bps_org_...
X-Bindplane-Account-ID: production  # REQUIRED per request
```

## 16.4 Permission Comparison

| Aspect | Classic Key | Scoped Key (Project) | Scoped Key (Org) |
|--------|-------------|---------------------|------------------|
| **Project Scope** | Embedded in key | Explicit list (or single) | All org projects |
| **Permissions** | Inherits creator's role | Explicit list | Explicit list |
| **Expiration** | None | Configurable TTL | Configurable TTL |
| **Write Ops (v1.105.0+)** | May be blocked | ✅ (with WriteX perms) | ✅ (with WriteX perms) |
| **Org-scoped** | No | No | Yes |
| **TTL** | None | Configurable | Configurable |
| **Audit Trail** | Shows creator | Shows key name | Shows key name |

## 16.5 Critical Limitations

### 16.5.1 Offline Upload

```
OFFLINE ARTIFACT UPLOAD
───────────────────────

❌ Classic Key:  FAILS (may be blocked on write)
❌ Scoped Key:   FAILS (WriteOfflineAgentVersions is no-op for API keys)
✅ Basic Auth:   WORKS (human username/password profile)

Evidence: v1.105.0 release notes state WriteOfflineAgentVersions 
"currently unlocks no operation" for API keys.
```

### 16.5.2 Org-Scoped Key Requirement

```
ORG-SCOPED KEY USAGE
────────────────────

Even with org-scoped key, EVERY REQUEST requires --project:

bindplane get collectors --profile org-key --project production  ✅
bindplane get collectors --profile org-key                        ❌ 401

The key grants PERMISSION across projects, but each operation
targets a SINGLE project via X-Bindplane-Account-ID header.
```

### 16.5.3 Classic Key Write Block

```
CLASSIC KEY RESTRICTIONS (v1.105.0+)
────────────────────────────────────

v1.105.0 enabled scoped keys by default and may restrict
classic keys from write endpoints (POST/PUT/DELETE).

If classic key gets 403 on write:
1. Switch to scoped key with WriteX permissions
2. OR use basic auth profile (human login)
```

## 16.6 API Key Management

### 16.6.1 Creation (UI Only)

**Project-scoped:**
1. Project Settings → API Keys → Create
2. Choose "Scoped"
3. Select permissions
4. Set TTL
5. Copy key (shown once!)

**Organization-scoped:**
1. Organization Settings → API Keys → Create
2. Choose "Scoped" + "Organization"
3. Select permissions
4. Set TTL
5. Copy key!

### 16.6.2 Rotation

```bash
# 1. Create new key with same permissions
# 2. Update all automation to use new key
# 3. Verify all systems working
# 4. Revoke old key in UI
```

### 16.6.3 Revocation

```bash
# UI: Project/Org Settings → API Keys → Delete
# Immediate effect - all requests with key fail
```

## 16.6.4 Audit Trail

| Key Type | Audit Log Shows |
|----------|-----------------|
| Classic Key | Creator's name |
| Scoped Key | Key name (not creator) |

## 16.7 Verification

**Verification: DOCS**  
**Source:** [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys), [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Scoped key read operations, upload requires basic auth  
**Date:** 2026-12-03

**UNVERIFIED:** Scoped key write operations, classic key write block

## 16.8 References

- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- [v1.105.0 Release Notes](https://docs.bindplane.com/changelog/nov-2026/readme)
- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)
- Evidence: `evidence/cli-help/bindplane-help.txt`