# Bindplane RBAC Permission Matrix

**Version:** v1.105.0  
**Evidence:** DOCS + LAB (partial)  
**Last verified:** 2026-12-03

---

## Role Hierarchy

```
ORGANIZATION
├── Organization Admin
│   ├── Creates/deletes projects
│   ├── Manages organization settings
│   ├── Issues organization-scoped API keys
│   ├── Views all projects
│   └── Manages org-level users
│
├── Organization User
│   └── Views organization details
│
└── PROJECT (belongs to org)
    ├── Project Admin
    │   ├── Manages users in project
    │   ├── Creates/edits/deletes configurations
    │   ├── Starts/pauses/resumes rollouts
    │   ├── Manages collector secret keys
    │   ├── Creates project-scoped API keys
    │   ├── Upgrades collectors
    │   ├── Deletes collectors
    │   └── Uploads offline artifacts (basic auth only)
    │
    ├── Project User
    │   ├── Installs collectors
    │   ├── Assigns configurations to collectors/fleets
    │   ├── Prepares config edits (drafts)
    │   ├── Views all project resources
    │   └── Cannot start rollouts
    │
    └── Project Viewer
        └── Read-only access to project resources
```

---

## Scoped API Key Permissions (v1.105.0+)

Scoped keys have **explicit permissions** (not inherited from creator). Created by Project Admin (project-scoped) or Org Admin (org-scoped).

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

**Key Limitation:** `WriteOfflineAgentVersions` exists but "currently unlocks no operation" for API keys. Offline upload requires human basic-auth profile.

---

## Complete Permission Matrix

| Administrative Operation | Org Admin | Org User | Project Admin | Project User | Project Viewer | Scoped Key (Project) | Scoped Key (Org) | Classic Key |
|--------------------------|-----------|----------|---------------|--------------|----------------|---------------------|------------------|-------------|
| **User Management** |
| Create user (local) | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invite IdP user to project | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Delete user from project | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Remove user from org | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Set project role | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Promote to Org Admin | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Demote from Org Admin | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Project Management** |
| Create project | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (WriteProjects) | ❌ |
| Delete project | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View all org projects | ✅ | ✅ | ✅ (own) | ✅ (own) | ✅ (own) | ✅ (ReadProjects) | ✅ | ✅ |
| **Configuration Management** |
| View configurations | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadConfigurations) | ✅ | ✅ |
| Create configuration | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ (WriteConfigurations) | ✅ | ✅ |
| Edit configuration (draft) | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ (WriteConfigurations) | ✅ | ✅ |
| Delete configuration | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (DeleteConfigurations) | ✅ | ✅ |
| View config history | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadConfigurationRevisions) | ✅ | ✅ |
| **Rollout Management** |
| View rollouts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadRollouts) | ✅ | ✅ |
| Start rollout | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| Pause/resume rollout | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| Advance progressive stage | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| **Collector Management** |
| View collectors | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadAgents) | ✅ | ✅ |
| Install collector (generate cmd) | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Label collector | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Upgrade collector | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Delete collector registration | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ (DeleteAgents) | ✅ | ✅ |
| View agent versions | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadAgentVersions) | ✅ | ✅ |
| **Offline Operations** |
| Upload artifacts | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ (no-op) | ❌ (no-op) | ❌ |
| Delete agent version | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| Sync versions (online) | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| **Secret Keys** |
| Create secret key | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| Set default secret | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| Delete secret key | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| **API Keys** |
| Create classic API key | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | N/A |
| Create scoped API key (project) | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | N/A |
| Create scoped API key (org) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | N/A |
| View API keys | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | N/A |
| **Audit & Monitoring** |
| Read audit events | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadBindplaneTelemetry) | ✅ | ✅ |
| Read notifications | ✅ | ✅ | ✅ | ✅ | ✅ | ? | ? | ? |
| View collector metrics | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadCollectorTelemetry) | ✅ | ✅ |
| **Integrations** |
| Configure Google SecOps | ✅ | ❌ | ✅ | ❌ | ❌ | ? | ? | ? |
| **Server Admin** |
| Database migrate | ✅ (server) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Database vacuum | ✅ (server) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Server config | ✅ (server) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Classic vs Scoped Keys

| Aspect | Classic Key | Scoped Key (bps_...) |
|--------|-------------|---------------------|
| **Project Scope** | Embedded in key | Explicit via `--project` / `X-Bindplane-Account-ID` |
| **Permissions** | Inherits creator's project role | Explicit permission list |
| **Expiration** | None (unless revoked) | Configurable TTL |
| **v1.105.0+ Write Ops** | May be blocked | Required for write endpoints |
| **Org-scoped** | No | Yes (Org Admin only) |
| **TTL** | None | Configurable |
| **Audit Trail** | Shows creator | Shows key name |
| **Offline Upload** | ❌ Blocked | ❌ No-op |

---

## CLI Profile → Permission Mapping

```
CLI Profile (client file)
    │
    ├── Basic Auth (user:pass)
    │       └──→ Human identity + Project role (from membership)
    │
    ├── Classic API Key
    │       └──→ Creator's project role (fixed)
    │
    └── Scoped API Key (bps_...)
            └──→ Explicit permissions + Project list
                    └──→ Requires --project per request
```

**Critical:** Profile name/renaming **does not change permissions**. Only the credential inside matters.

---

## Verification Needed (UNVERIFIED)

| Operation | Scoped Key (Project) | Scoped Key (Org) | Classic Key |
|-----------|---------------------|------------------|-------------|
| Delete agent version | ? | ? | ? |
| Sync versions (online) | ? | ? | ? |
| Manage secret keys | ? | ? | ? |
| Configure integrations | ? | ? | ? |
| Classic key write block | N/A | N/A | Verify |

---

## Verification

**Verification: DOCS**  
**Source:** [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys), [RBAC](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Basic auth, scoped key read operations, upload requires basic auth  
**Date:** 2026-12-03

**UNVERIFIED:** Many scoped key write operations, classic key write block

---

## References

- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- [RBAC Reference](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- [Users API](https://docs.bindplane.com/cli-and-api/api/users)
- Evidence: `evidence/cli-help/` (all CLI help)