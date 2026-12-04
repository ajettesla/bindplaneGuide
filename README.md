# Bindplane Field Guide V2

**Complete Technical Handbook for Self-Hosted Bindplane Operations, SecOps Integration, Authentication, and Offline Hosting**

> **Target versions:** Bindplane Server/CLI v1.105.1 (lab tested) · Collector v1.113.1  
> **Audience:** SIEM engineers, Security engineers, Platform engineers, Infrastructure administrators, OpenTelemetry engineers, Google SecOps engineers

---

## 📖 Main Document

**[BINDPLANE_FIELD_GUIDE_V2.md](BINDPLANE_FIELD_GUIDE_V2.md)** — Complete technical handbook (17,744 lines)

---

## 📚 Contents Overview

| Part | Topic | Chapters |
|------|-------|----------|
| **I** | Fundamentals & Architecture | 4 |
| **II** | Internal Components & Deployment | 10 |
| **III** | Identity, Access & Administration | 7 |
| **IV** | Collector & Telemetry Engineering | 8 |
| **V** | Google SecOps Integration | 5 |
| **VI** | Offline Deployment & Operations | 6 |
| **VII** | Operations | 6 |
| **VIII** | Troubleshooting | 7 |
| **Reference** | CLI, API, RBAC, Server Settings, Ports, Versions, References | 7 |

**Total:** 53 chapters + 7 reference sections + 26 practical labs

---

## 🔬 Evidence Standards

Every claim tagged with evidence label:

| Label | Meaning |
|-------|---------|
| **LAB** | Tested in identified environment (version, OS, date) |
| **DOCS** | Supported by official Bindplane/Google documentation |
| **SPEC** | Supported by OpenTelemetry/NATS/PostgreSQL specifications |
| **UNVERIFIED** | Requires investigation |

---

## 🎯 Version Baseline

| Component | Version |
|-----------|---------|
| Bindplane Server | v1.105.1 (lab tested) |
| Bindplane CLI | v1.105.1 |
| Bindplane Collector | v1.113.1 |
| PostgreSQL | 15 |
| NATS | 2.10+ |
| OpenTelemetry | 0.100+ |

---

## 🔗 Key External References

| Resource | Link |
|----------|------|
| Bindplane Documentation | https://docs.bindplane.com/ |
| OpenTelemetry Collector | https://opentelemetry.io/docs/collector/ |
| OpAMP Specification | https://opentelemetry.io/docs/specs/opamp/ |
| Google SecOps Docs | https://docs.cloud.google.com/chronicle/docs |
| Google WIF | https://cloud.google.com/iam/docs/workload-identity-federation |

---

## ⚠️ Disclaimer

Based on **Bindplane Server/CLI v1.105.x** and **Collector v1.113.x** lab environment. Features in newer versions may differ. Always verify against official documentation for your specific version.

**Not official Bindplane/Google documentation.** Community-maintained field guide based on lab testing and public documentation.