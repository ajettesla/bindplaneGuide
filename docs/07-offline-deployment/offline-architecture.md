# Chapter 35: Offline Deployment Architecture

## 35.1 Introduction

Offline deployment runs Bindplane in networks without internet access. This requires local package hosting, internal artifact distribution, and careful dependency management.

## 35.1 Deployment Models

```
OFFLINE DEPLOYMENT MODELS
─────────────────────────

┌─────────────────────────────────────────────────────────────────────────────┐
│ MODE 1: SERVER RESTRICTED, COLLECTORS ONLINE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INTERNET                          RESTRICTED NETWORK                      │
│  ┌─────────────┐                     ┌─────────────────────────────────┐   │
│  │ GitHub      │                     │  Bindplane Server               │   │
│  │ Releases    │────────────────────▶│  (Offline mode)                 │   │
│  └─────────────┘   Artifact Upload    │  • Packages hosted locally      │   │
│                                     │  • Collectors download from here  │   │
│                                     │  • License required               │   │
│                                     └─────────────────────────────────┘   │
│                                                                             │
│  Collectors: Can reach server, cannot reach internet                      │
│  Use Case: DMZ server, internal collectors                                 │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ MODE 2: SERVER ONLINE, COLLECTORS RESTRICTED                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INTERNET                          RESTRICTED NETWORK                      │
│  ┌─────────────┐                     ┌─────────────────────────────────┐   │
│  │ GitHub      │                     │  Bindplane Server               │   │
│  │ Releases    │                     │  (Online mode)                  │   │
│  └──────┬──────┘                     │  • Syncs from GitHub            │   │
│         │                            │  • Hosts packages locally       │   │
│         │ Artifact Sync              │                                   │   │
│         ▼                            ▼                                   │   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    RESTRICTED COLLECTORS                        │   │
│  │  • Download packages from server                                │   │
│  │  • No internet access                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Use Case: Air-gapped collector segments                                   │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ MODE 3: FULLY AIR-GAPPED (SERVER + COLLECTORS OFFLINE)                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  STAGING MACHINE                    AIR-GAPPED NETWORK                      │
│  (Internet Access)                  (No Internet)                          │
│  ┌─────────────┐                     ┌─────────────────────────────────┐   │
│  │ Download    │                     │  Bindplane Server               │   │
│  │ Artifacts   │──── Sneakernet ────▶│  (Offline mode)                 │   │
│  │ from GitHub │   (USB/DVD/         │  • Packages hosted locally      │   │
│  │ Verify      │    Secure Copy)     │  • License required             │   │
│  └─────────────┘                     │  • Collectors download from here│   │
│                                     └─────────────────────────────────┘   │
│                                                                             │
│  Use Case: Classified networks, regulatory compliance                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 35.2 Edition Requirements

| Feature | Community | Google Edition | Enterprise |
|---------|-----------|----------------|------------|
| Offline Package Hosting | ❌ | ✅ | ✅ |
| Embedded NATS (HA) | ❌ | ❌ | ✅ |
| Google SecOps Integration | ❌ | ✅ | ✅ |
| Advanced Filters | ❌ | Enterprise+ | ✅ |

**Minimum:** Google Edition or Enterprise Edition license required.

## 35.3 Offline Server Configuration

```yaml
# bindplane.yaml
offline: true
licenseFile: "/etc/bindplane/license"

agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "0"  # Disable auto-sync
```

## 35.4 Verification

**Verification: DOCS**  
**Source:** [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1 offline mode  
**Tested:** Server startup offline, artifact upload, collector install  
**Date:** 2026-12-03

**UNVERIFIED:** Full air-gapped deployment, multi-platform artifact hosting

## 35.5 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- Evidence: `evidence/cli-help/serve-full.txt` (offline flag), `evidence/cli-help/upload-help.txt`