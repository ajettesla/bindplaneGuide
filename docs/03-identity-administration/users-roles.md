# Chapter 13: Users, Roles, and Memberships

## 13.1 Introduction

This chapter covers user lifecycle management, role assignment, and membership operations in Bindplane.

## 13.2 User Lifecycle

### 13.2.1 User Creation

**System Auth (Local):**
```bash
# Admin creates user directly
bindplane add user --email alice@acme.com --name alice --create --profile admin
```

**OIDC/LDAP (External IdP):**
```bash
# User must exist in IdP first
# First login creates Bindplane account
# Then admin assigns roles
```

### 13.2.2 User Invitation

```bash
# Invite user to project (creates if --create)
bindplane add user --email alice@acme.com --name alice --create --profile admin

# Default role: Project User
# Admin can change role immediately
bindplane user set-project-role <user-id> --role admin --profile admin
```

### 13.2.3 User Removal

```bash
# Remove from project only
bindplane delete user <user-id> --profile admin

# Remove from organization entirely (also removes from all projects)
bindplane user remove-from-org <user-id> --profile org-admin
```

## 13.3 Role Hierarchy

```
ORGANIZATION
├── Organization Admin
│   ├── Creates/deletes projects
│   ├── Manages organization settings
│   ├── Issues organization-scoped API keys
│   ├── Views all projects
│   ├── Manages org-level users
│   └── Promotes/demotes Org Admins
│
├── Organization User
│   └── Views organization details
│
└── PROJECT (belongs to org)
    ├── Project Admin
    │   ├── Manages project users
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

## 13.4 Membership Operations

### 13.4.1 Adding Users to Projects

```bash
# Invite existing user to project
bindplane add user --email alice@acme.com --name alice --profile admin

# Create new user (System auth only) and add to project
bindplane add user --email bob@acme.com --name bob --create --profile admin
```

### 13.4.2 Changing Project Roles

```bash
# Promote to Project Admin
bindplane user set-project-role <user-id> --role admin --profile admin

# Demote to Project User
bindplane user set-project-role <user-id> --role user --profile admin

# Demote to Project Viewer
bindplane user set-project-role <user-id> --role viewer --profile admin
```

### 13.4.3 Organization Roles

```bash
# Promote to Organization Admin
bindplane user promote-org-admin <user-id> --profile org-admin

# Demote from Organization Admin (keeps project memberships)
bindplane user demote-org-admin <user-id> --profile org-admin
```

### 13.4.4 Complete Removal

```bash
# Remove from organization (also removes from all projects)
bindplane user remove-from-org <user-id> --profile org-admin
```

## 13.5 Group Mapping (OIDC/LDAP)

### 13.5.1 OIDC Group Claims

```yaml
auth:
  type: oidc
  oidc:
    groupClaim: "groups"
    adminGroups: ["bindplane-admins"]
    customClaims:
      groups: "groups"
      adminGroupName: "bindplane-admins"
      userGroupName: "bindplane-users"
      viewerGroupName: "bindplane-viewers"
      orgAdminGroupName: "bindplane-org-admins"
```

**Mapping:**
| IdP Group | Bindplane Role |
|-----------|----------------|
| bindplane-admins | Organization Admin |
| bindplane-org-admins | Organization Admin |
| bindplane-users (project) | Project User |
| bindplane-viewers (project) | Project Viewer |

### 13.5.2 LDAP Group Mapping

```yaml
auth:
  type: ldap
  ldap:
    groupSearchBase: "ou=groups,dc=example,dc=com"
    groupFilter: "(member=%s)"
    # Groups mapped manually in Bindplane after first login
```

## 13.6 User Management CLI Reference

### 13.6.1 List Users

```bash
# Project users
bindplane get users --profile admin

# Organization users (Org Admin only)
bindplane get organization-users --profile org-admin
```

**Output:**
```
ID                                    EMAIL              NAME    PROJECT_ROLE   ORG_ROLE
user-abc123                           alice@acme.com     alice   admin          member
user-def456                           bob@acme.com       bob     user           member
```

### 13.6.2 Invite/Create User

```bash
bindplane add user --email alice@acme.com --name alice [--create] --profile admin
```

**Flags:**
- `--create` - Create user if not exists (System auth only)

### 13.6.3 Set Project Role

```bash
bindplane user set-project-role <user-id> --role <admin|user|viewer> --profile admin
```

### 13.6.4 Organization Admin Operations

```bash
# Promote to Org Admin
bindplane user promote-org-admin <user-id> --profile org-admin

# Demote from Org Admin
bindplane user demote-org-admin <user-id> --profile org-admin

# Remove from Org (cascades to projects)
bindplane user remove-from-org <user-id> --profile org-admin
```

### 13.6.5 Remove from Project

```bash
bindplane delete user <user-id> --profile admin
```

## 13.7 Default Roles

| Context | Default Role |
|---------|--------------|
| New user added to project | Project User |
| First OIDC login in adminGroups | Organization Admin |
| Project creator | Project Admin |
| Organization creator | Organization Admin |

## 13.8 Permission Inheritance

```
ORG ADMIN
    │
    ├── Implicit Project Admin on ALL projects
    ├── Can manage any project's users
    ├── Can create org-scoped API keys
    └── Can delete any project

PROJECT ADMIN
    │
    ├── Full control within project
    ├── Cannot access other projects
    └── Cannot manage org settings

PROJECT USER
    │
    ├── Read/Write configs (drafts)
    ├── Assign configs to collectors
    ├── Install collectors
    └── Cannot start rollouts

PROJECT VIEWER
    │
    └── Read-only everything
```

## 13.9 Verification

**Verification: DOCS**  
**Source:** [RBAC Documentation](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1 System auth  
**Tested:** User invite, role changes, org admin promotion  
**Date:** 2026-12-03

**UNVERIFIED:** OIDC group mapping, LDAP group mapping

## 13.10 References

- [RBAC Reference](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- [Users API](https://docs.bindplane.com/cli-and-api/api/users)
- [CLI User Commands](https://docs.bindplane.com/cli-and-api/cli/reference)
- Evidence: `evidence/cli-help/user-help.txt`, `evidence/cli-help/add-help.txt`