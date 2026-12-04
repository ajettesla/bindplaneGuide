# Chapter 15: CLI Profiles

## 15.1 Introduction

A CLI profile is a **client-side configuration file** that stores connection settings for the Bindplane CLI. It contains no identity or permissions itself—only the credential that will be presented to the server.

## 15.2 Profile Structure

### 15.2.1 Storage Location

```
~/.config/bindplane/profiles/
├── default          (symlink to active profile)
├── profile-name.yaml
└── ...
```

### 15.2.2 Profile Contents

```yaml
# ~/.config/bindplane/profiles/my-profile.yaml
remote_url: "https://bindplane.example.com"
web_url: "https://bindplane.example.com"
username: "alice@acme.com"
password: "********"          # or api_key
api_key: "bps_..."          # alternative to username/password
project: "production"
tls_ca: []
tls_cert: ""
tls_key: ""
tls_min_version: "1.3"
tls_skip_verify: false
```

## 15.3 Profile Commands

### 15.3.1 Create/Update Profile

```bash
# Basic auth profile
bindplane profile set my-profile \
  --remote-url https://bp.example.com \
  --username alice@acme.com --password 'secret' \
  --project production

# Scoped API key profile
bindplane profile set my-profile \
  --remote-url https://bp.example.com \
  --api-key bps_abc123... \
  --project production

# Classic API key profile (no project needed)
bindplane profile set my-profile \
  --remote-url https://bp.example.com \
  --api-key classic-key...
```

### 15.3.2 Profile Management

```bash
# Set default profile
bindplane profile use my-profile

# Show active profile
bindplane profile current

# List all profiles
bindplane profile list

# Show profile details (includes secrets!)
bindplane profile get my-profile

# Delete profile
bindplane profile delete my-profile
```

## 15.4 Profile Selection Priority

| Priority | Method |
|----------|--------|
| 1 | `--profile <name>` flag on command |
| 2 | `BINDPLANE_PROFILE` environment variable |
| 3 | Default profile (`~/.config/bindplane/profiles/default` symlink) |

## 15.5 Profile vs Identity vs Permissions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROFILE ≠ IDENTITY ≠ PERMISSIONS                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PROFILE (client file)                    IDENTITY (server)                │
│  ─────────────────────                    ─────────────────                │
│  • remote_url                             • User account in Bindplane       │
│  • Credential (one of:)                   • Org/Project membership          │
│    - username + password                     • Role assignments              │
│    - classic API key                      • Group mappings (OIDC/LDAP)      │
│    - scoped API key                       • API key ownership               │
│  • Default project                        │                                   │
│  • TLS settings                                                         │
│                                                                             │
│  Renaming profile ≠ changing permissions                                  │
│  Copying profile to another machine ≠ sharing identity                    │
│  Profile name is arbitrary (my-profile, admin-cli, prod, etc.)            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 15.6 Credential Types in Profiles

### 15.6.1 Basic Authentication

```bash
bindplane profile set human-profile \
  --remote-url https://bp.example.com \
  --username alice@acme.com --password 'secret' \
  --project production
```

**Use for:** Interactive human work, offline uploads (required)

**Server validation:** Username/password → Session → Human roles

### 15.6.2 Scoped API Key

```bash
bindplane profile set automation-profile \
  --remote-url https://bp.example.com \
  --api-key bps_abc123... \
  --project production
```

**Use for:** Automation, CI/CD, least-privilege scripts

**Server validation:** Scoped key → Explicit permissions + Project list

**Required headers per request:**
- `X-Bindplane-Api-Key: bps_...`
- `X-Bindplane-Account-ID: <project-id>`

### 15.6.3 Classic API Key

```bash
bindplane profile set legacy-profile \
  --remote-url https://bp.example.com \
  --api-key classic-key...
```

**Use for:** Legacy automation (being phased out)

**Server validation:** Classic key → Creator's project role

**Header:** `X-Bindplane-Api-Key: <key>` (project embedded)

## 15.7 Org-Level vs Project-Level Profiles

### 15.7.1 Project-Level Profile

```bash
# Most common - tied to specific project
bindplane profile set prod-profile \
  --remote-url https://bp.example.com \
  --username alice --password '...' \
  --project production
```

**Use for:** Daily operations in one project

### 15.7.2 Organization-Level Profile

```bash
# Org-scoped key works across projects
bindplane profile set org-profile \
  --remote-url https://bp.example.com \
  --api-key bps_org_... \
  # No default project - must specify per command
```

**Usage requires `--project` per command:**
```bash
bindplane get collectors --profile org-profile --project production
bindplane get collectors --profile org-profile --project staging
```

## 15.8 Profile Security

### 15.8.1 File Permissions

```bash
# Profiles contain secrets - restrict access
chmod 600 ~/.config/bindplane/profiles/*.yaml
chmod 700 ~/.config/bindplane/profiles/
```

### 15.8.2 Credential Exposure

```bash
# WARNING: Shows secrets in plaintext!
bindplane profile get my-profile

# Output includes:
#   username: alice@acme.com
#   password: ******** (or actual if not masked)
#   api_key: bps_abc123...
```

### 15.8.3 Profile Sharing

**Never share profile files** - they contain credentials.

**Instead:** Each user creates their own profile with their own credentials.

## 15.9 Profile Troubleshooting

### 15.9.1 Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Invalid/missing credential, wrong auth method, expired token, scoped key missing `--project` | Check credential, add `--project` for scoped keys |
| `403 Forbidden` | Valid credential but insufficient role/scope | Check role, scoped key permissions |
| `no Host in request URL` | Profile missing `--remote-url` | `bindplane profile set ... --remote-url ...` |
| `server gave HTTP response to HTTPS client` | HTTP profile connecting to HTTPS server | Use `https://` in `--remote-url` |

### 15.9.2 Three Diagnostic Experiments

```bash
# EXPERIMENT 1: Same key, different profile names
bindplane profile set test-a --remote-url https://bp.lab --api-key "$KEY" --project lab
bindplane profile set test-b --remote-url https://bp.lab --api-key "$KEY" --project lab
bindplane get agents --profile test-a   # Works
bindplane get agents --profile test-b   # Works (same authority)

# EXPERIMENT 2: Same profile name, different credential
bindplane profile set admin-cli --remote-url https://bp.lab --username admin --password '...'
bindplane get agents --profile admin-cli   # Works (human admin)
bindplane profile set admin-cli --remote-url https://bp.lab --api-key "$VIEWER_KEY" --project lab
bindplane get agents --profile admin-cli   # 403 if key lacks ReadAgents

# EXPERIMENT 3: Same scoped key, different project
bindplane get agents --profile lab-inventory --project lab      # Works
bindplane get agents --profile lab-inventory --project prod     # 401 (key not scoped for prod)
```

## 15.10 Verification

**Verification: DOCS**  
**Source:** [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Profile creation, switching, credential types, 401/403 diagnosis  
**Date:** 2026-12-03

## 15.11 References

- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)
- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- Evidence: `evidence/cli-help/profile-help.txt`, `evidence/cli-help/bindplane-help.txt`