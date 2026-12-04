# Practical Labs

This directory contains hands-on exercises for Bindplane Field Guide V2.

## Lab Structure

Each lab directory contains:
- `README.md` - Lab objectives, prerequisites, and steps
- `scripts/` - Automation scripts for the lab
- `configs/` - Configuration files used in the lab
- `verification.md` - Expected results and verification steps

## Lab Index

| Lab | Title | Status |
|-----|-------|--------|
| 01 | Install standalone Bindplane with PostgreSQL | 📋 Planned |
| 02 | Explore server configuration file | 📋 Planned |
| 03 | Create and inspect CLI profiles | 📋 Planned |
| 04 | Investigate users, roles, and permissions | 📋 Planned |
| 05 | Create classic and scoped API keys | 📋 Planned |
| 06 | Register a Linux collector | 📋 Planned |
| 07 | Register a Windows collector | 📋 Planned |
| 08 | Collect Linux and Windows logs | 📋 Planned |
| 09 | Configure TCP and UDP listeners | 📋 Planned |
| 10 | Configure Syslog and Cisco ASA sources | 📋 Planned |
| 11 | Configure OTLP/gRPC and OTLP/HTTP | 📋 Planned |
| 12 | Enable TLS and test certificate trust | 📋 Planned |
| 13 | Deploy a telemetry gateway | 📋 Planned |
| 14 | Deploy an OpAMP Gateway | 📋 Planned |
| 15 | Integrate Google SecOps using JSON credentials | 📋 Planned |
| 16 | Investigate and configure WIF | 📋 Planned |
| 17 | Collect Bindplane audit logs | 📋 Planned |
| 18 | Monitor server and collector metrics | 📋 Planned |
| 19 | Configure offline package hosting | 📋 Planned |
| 20 | Upload and inspect collector artifacts | 📋 Planned |
| 21 | Install offline Linux and Windows collectors | 📋 Planned |
| 22 | Upgrade collectors through Bindplane | 📋 Planned |
| 23 | Test configuration rollback | 📋 Planned |
| 24 | Deploy a multi-server event bus | 📋 Planned |
| 25 | Simulate server and dependency failures | 📋 Planned |
| 26 | Back up and restore the environment | 📋 Planned |

## Lab Template

Each lab follows this structure:

```markdown
# Lab XX: [Title]

## Objective
What you will learn and accomplish.

## Prerequisites
- Required access/permissions
- Required infrastructure
- Required software versions

## Architecture
Diagram showing the lab topology.

## Steps
1. Step 1...
2. Step 2...

## Verification
How to confirm the lab worked correctly.

## Cleanup
How to reset the environment.
```

## Lab Evidence Standards

Each lab must record:
- **Environment**: OS, Bindplane version, Collector version
- **Commands executed**: Exact commands with output
- **Expected results**: What should happen
- **Actual results**: What actually happened
- **Troubleshooting**: Any issues encountered and resolutions
- **Evidence label**: LAB/DOCS/SPEC/UNVERIFIED

---

*Labs are documented in the consolidated guide at `docs/09-troubleshooting/labs.md`*