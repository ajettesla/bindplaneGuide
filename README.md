# Bindplane Field Guide

**Complete reference for self-hosted Bindplane operations, SecOps integration, authentication, and offline hosting.**

> **Target versions:** Bindplane Server/CLI v1.105.0 · Collector v1.113.1  
> **Audience:** Platform engineers running self-hosted Bindplane with Google SecOps

---

## 📖 Contents

| File | Description |
|------|-------------|
| [`BINDPLANE_FIELD_GUIDE.md`](BINDPLANE_FIELD_GUIDE.md) | Complete field guide (this is the main document) |

---

## 🎯 What This Covers

### Bird's Eye View (Section 1)
- How all components connect: management plane vs data plane
- Component linkage map showing flow from human → profile → credential → server → PostgreSQL → event bus/OpAMP → collectors → destinations

### Core Architecture (Section 2)
- Component ownership matrix (what each piece owns, survives restart, scales)
- Management state vs data state distinction

### Deployment & Event Bus (Section 3)
- Decision matrix: Cloud vs self-hosted, VM vs K8s, single vs HA
- Three event bus modes: Local, NATS, Google PubSub
- Why event bus exists (two-server notification problem)

### Authentication (Section 4)
- **Myth buster:** Self-hosted CAN have multiple users
- Three auth modes: System, OIDC, LDAP — with config examples
- Migration from System → OIDC/LDAP

### RBAC (Section 5)
- Role hierarchy: Org Admin → Project Admin/User/Viewer
- Human roles vs scoped API keys
- Scoped key permissions table (v1.105.0+)
- CLI commands for user/role management

### Profiles & Credentials (Section 6)
- The 4 identity layers causing 403/401 confusion
- 401 vs 403 meaning and causes
- Three experiments to isolate auth problems
- Profile setup recipes (basic login, scoped key, classic key)
- Visual flow: CLI command → profile → HTTP request → server validation

### Offline Package Hosting (Section 7)
- Edition requirements (Enterprise/Google edition)
- Upload flow and why 403/500/timeout happens
- Troubleshooting checklist
- Artifact archive structure
- CLI upload flow

### SecOps Pipeline (Section 8)
- Three filter locations: Edge, Gateway, Google-side — tradeoffs
- Ingestion API vs Pipeline API distinction
- Google-side pipeline order
- Bindplane → SecOps integration setup
- Edition gates for features

### Configuration Lifecycle (Section 9)
- Core concepts: Catalog → Software → Configured input → Processor → Destination → Assignment → Revision
- Assignment precedence (why labels might not work)
- Gateway: three meanings
- Rollout types: Standard vs Progressive
- Complete end-to-end walkthrough with CLI commands
- Verification checklist

### Troubleshooting (Section 10)
- Symptom → Layer → Discriminating check → Likely cause matrix

### CLI Quick Reference (Section 11)
- Commands grouped by owner (client vs server) and whether they change state

---

## 🚀 Quick Start

```bash
# Read the full guide
cat BINDPLANE_FIELD_GUIDE.md

# Or view specific sections
grep -n "## 6\." BINDPLANE_FIELD_GUIDE.md -A 100 | head -150  # Profiles & Credentials
grep -n "## 7\." BINDPLANE_FIELD_GUIDE.md -A 100 | head -150  # Offline Hosting
```

---

## 🔗 Key Vendor Documentation

| Topic | Link |
|-------|------|
| Architecture overview | https://docs.bindplane.com/ |
| Core concepts | https://docs.bindplane.com/core-concepts |
| High availability | https://docs.bindplane.com/production-checklist/bindplane/high-availability |
| RBAC reference | https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac |
| Authentication modes | https://docs.bindplane.com/configuration/bindplane/authentication |
| Scoped API keys | https://docs.bindplane.com/cli-and-api/scoped-api-keys |
| Offline package hosting | https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades |
| CLI reference | https://docs.bindplane.com/cli-and-api/cli/reference |
| Google collector deployment | https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent |
| Google SecOps data processing | https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline |

---

## 📝 Version Note

This guide targets **Bindplane Server/CLI v1.105.0** and **Collector v1.113.1**.  
Update version references when upgrading — especially for:
- Scoped API key behavior (enabled by default in v1.105.0)
- Windows package selection changes (v1.105.0 release notes)
- Offline upload API key permission limitations

---

## 🤝 Contributing

This is a living document. If you find gaps or errors:
1. Open an issue
2. Submit a PR with corrections
3. Add version-specific notes when upgrading

---

*Generated for Bindplane lab use. Not official Bindplane/Google documentation.*