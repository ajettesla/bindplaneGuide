# Chapter 48: Authentication Errors

## 48.1 Introduction

Authentication failures are the most common Bindplane issues. This chapter provides a systematic approach to diagnosing and resolving 401/403 errors.

## 48.1 Error Codes

| Code | Name | Meaning |
|------|------|---------|
| 401 | Unauthorized | "I don't know who you are" - invalid/missing credentials |
| 403 | Forbidden | "I know you, but you can't do this" - insufficient permissions |

## 48.2 401 Unauthorized - Diagnostic Flow

```
401 UNAUTHORIZED
────────────────

1. CHECK CREDENTIAL PRESENCE
   ├─ Profile has credential? (basic auth / API key)
   ├─ Credential not expired?
   ├─ Correct header format?
   │
   ├─ YES → 2. VALIDATE CREDENTIAL TYPE
   │         ├─ Basic auth → Verify username/password
   │         ├─ Classic key → Verify key exists, not revoked
   │         ├─ Scoped key → Verify key exists, not expired
   │         └─ Collector secret → Verify in PostgreSQL
   │
   └─ NO → Add credential to profile

2. VALIDATE CREDENTIAL TYPE
   ├─ VALID → 3. CHECK PROJECT SCOPE
   │         ├─ Scoped key: --project / X-Bindplane-Account-ID present?
   │         ├─ Classic key: Project embedded in key?
   │         └─ Basic auth: Profile project matches target?
   │
   └─ INVALID → Fix credential (rotate key, update password)

3. CHECK PROJECT SCOPE
   ├─ MATCHES → 4. CHECK ENDPOINT PERMISSIONS
   │         ├─ Operation allowed for role/key scope?
   │         ├─ Auth method supported for endpoint?
   │         └─ Resource exists?
   │
   └─ MISMATCH → Fix --project flag or key scope

4. CHECK ENDPOINT PERMISSIONS
   ├─ ALLOWED → 5. CHECK SERVER AUTH CONFIG
   │         ├─ auth.type matches credential type?
   │         ├─ agents.auth-type matches collector auth?
   │         └─ LDAP/OIDC provider reachable?
   │
   └─ DENIED → Grant required permission/role
```

## 48.3 Common 401 Scenarios

### 48.3.1 Missing Credential

```bash
# Error: 401 Unauthorized
# Cause: No credential in profile
bindplane get agents --profile my-profile

# Fix: Set credential
bindplane profile set my-profile --remote-url https://bp.example.com \
  --username alice --password 'secret' --project production
```

### 48.3.2 Expired Scoped Key

```bash
# Error: 401 Unauthorized
# Cause: Scoped key expired
# Check key expiry in UI
# Fix: Create new scoped key
```

### 48.3.3 Scoped Key Missing Project Header

```bash
# Error: 401 Unauthorized
# Cause: Scoped key requires X-Bindplane-Account-ID
bindplane get agents --api-key bps_... --remote-url https://bp.example.com
# Missing --project!

# Fix:
bindplane get agents --api-key bps_... --remote-url https://bp.example.com --project production
```

### 48.3.4 Invalid Collector Secret Key

```bash
# Collector logs: "invalid secret key"
# Cause: Secret key mismatch or deleted
# Check:
bindplane secret get --profile admin

# Fix: Update collector manager.yaml with current key
```

### 48.3.5 OIDC Token Expired

```bash
# Error: 401 on UI/API after idle
# Cause: Session/token expired
# Fix: Re-login to UI, or refresh CLI token
```

## 48.4 403 Forbidden - Diagnostic Flow

```
403 FORBIDDEN
──────────────

1. CREDENTIAL VALID (not 401)
   │
   ▼
2. CHECK ROLE/SCOPE PERMISSIONS
   ├─ Human: Project role (admin/user/viewer)?
   ├─ Scoped Key: Has required WriteX/ReadX permission?
   ├─ Classic Key: Creator's role sufficient?
   └─ Collector: Secret key valid for project?
   │
   ▼
3. CHECK OPERATION TYPE
   ├─ Read (GET): Viewer + ReadX permissions
   ├─ Write (POST/PUT): Admin + WriteX permissions
   ├─ Delete: Admin + DeleteX permissions
   └─ Upload: Basic auth + Admin (scoped keys fail!)
   │
   ▼
4. CHECK AUTH METHOD RESTRICTIONS
   ├─ v1.105.0+: Write endpoints may block classic keys
   ├─ Scoped keys: Require explicit WriteX permissions
   └─ Upload: Only basic auth works
   │
   ▼
5. CHECK RESOURCE EXISTENCE
   ├─ Target resource exists?
   ├─ Project matches?
   └─ Resource not deleted?
```

## 48.5 Common 403 Scenarios

### 48.5.1 Scoped Key Missing Write Permission

```bash
# Error: 403 Forbidden on rollout start
# Cause: Scoped key lacks WriteRollouts permission
# Fix: Update key permissions in UI, or use basic auth profile
```

### 48.5.2 Project User Cannot Start Rollout

```bash
# Error: 403 Forbidden on rollout start
# Cause: Project User role cannot start rollouts
# Fix: Promote to Project Admin, or use Project Admin profile
bindplane user set-project-role <user-id> --role admin --profile admin
```

### 48.5.3 Classic Key Blocked on Write Endpoint

```bash
# Error: 403 Forbidden on apply/rollout
# Cause: v1.105.0+ may restrict classic keys from write endpoints
# Fix: Use scoped key with WriteX permissions, or basic auth
```

### 48.5.4 Scoped Key Used for Offline Upload

```bash
# Error: 403 Forbidden on upload agent-upgrade
# Cause: WriteOfflineAgentVersions is no-op for API keys
# Fix: Use human basic-auth profile
bindplane upload agent-upgrade ./artifacts.tar.gz --profile admin-human
```

### 48.5.5 Org-Scoped Key Without Project

```bash
# Error: 401/403 on org-scoped key
# Cause: X-Bindplane-Account-ID required per request
bindplane get agents --profile org-key
# Missing --project!

# Fix:
bindplane get agents --profile org-key --project production
```

## 48.6 Diagnostic Commands

### 48.6.1 Test Credential

```bash
# Test basic auth
curl -u user:pass https://bindplane.example.com/api/v1/organization

# Test scoped key
curl -H "X-Bindplane-Api-Key: bps_..." \
  -H "X-Bindplane-Account-ID: production" \
  https://bindplane.example.com/api/v1/organization

# Test classic key
curl -H "X-Bindplane-Api-Key: classic-key" \
  https://bindplane.example.com/api/v1/organization
```

### 48.6.2 Check Profile Credential

```bash
bindplane profile get my-profile
# Verify credential type and project
```

### 48.6.3 Check User Role

```bash
bindplane get users --profile admin
# Check PROJECT_ROLE column
```

### 48.6.4 Check Scoped Key Permissions

```bash
# UI: Project Settings → API Keys → View key details
# Or API: GET /api/v1/api-keys/{id}
```

## 48.7 Verification

**Verification: DOCS**  
**Source:** [Authentication](https://docs.bindplane.com/configuration/bindplane/authentication), [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** 401/403 scenarios, scoped vs classic keys, upload auth  
**Date:** 2026-12-03

**UNVERIFIED:** OIDC/LDAP auth errors, OAuth collector auth, WIF errors

## 48.8 References

- [Authentication](https://docs.bindplane.com/configuration/bindplane/authentication)
- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)
- [RBAC](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- Evidence: `evidence/cli-help/profile-help.txt`, `evidence/cli-help/secret-help.txt`