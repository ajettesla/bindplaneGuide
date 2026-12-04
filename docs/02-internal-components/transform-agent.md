# Chapter 9: Transform Agent

## 9.1 Introduction

The Transform Agent is a separate component that executes **Live Preview** - testing processor transformations (filter, parse, transform) against sample data before deploying to production collectors.

## 9.2 Purpose

### The Problem: Blind Configuration Changes

Without Live Preview:
1. Admin edits processor config (e.g., complex OTTL transform)
2. Deploys via rollout
3. Collector applies, restarts pipeline
4. **Production data transformed incorrectly**
5. Logs lost, alerts fire, rollback needed

### The Solution: Live Preview

```
LIVE PREVIEW FLOW
─────────────────

1. Admin edits processor in UI
2. Admin provides sample log records
3. UI sends sample + processor config to Transform Agent
4. Transform Agent executes processor pipeline on samples
5. Transform Agent returns transformed output
6. Admin sees before/after comparison
7. Admin confidently deploys via rollout
```

## 9.3 Architecture

```
TRANSFORM AGENT ARCHITECTURE
────────────────────────────

┌─────────────┐         ┌──────────────────┐         ┌─────────────────┐
│   Bindplane │         │  Transform Agent │         │  Collector      │
│   Server    │         │  (Go binary)     │         │  (Reference)    │
│             │         │                  │         │                 │
│  ┌────────┐ │         │  ┌────────────┐  │         │  Same processor │
│  │ Live   │ │         │  │ OTTL       │  │         │  implementations │
│  │ Preview│ │────────▶│  │ Executor   │  │         │  Ensure parity  │
│  │ API    │ │         │  │            │  │         │                 │
│  └────────┘ │         │  └────────────┘  │         └─────────────────┘
│             │         │                  │
│             │         │  ┌────────────┐  │
│             │         │  │ Sample     │  │
│             │         │  │ Processor  │  │
│             │         │  └────────────┘  │
│             │         └──────────────────┘
└─────────────┘
      │
      ▼
┌──────────────────┐
│  Transform Agent │
│  Binaries Folder │
│  (--transform-   │
│  agent-transform-│
│  agents-folder)  │
└──────────────────┘
```

## 9.4 Modes

### 9.4.1 Local Mode (Default)

```
LOCAL TRANSFORM AGENT
─────────────────────

Bindplane Server manages agent lifecycle:
1. Downloads/updates agent binary on startup
2. Spawns agent as child process
3. Communicates via gRPC (localhost)
4. Restarts agent on failure

Configuration:
transformAgent:
  enableRemote: false
  transformAgentsFolder: "/home/teja/.bindplane/transform-agents"
```

### 9.4.2 Remote Mode (HA / Scale)

```
REMOTE TRANSFORM AGENTS
───────────────────────

┌─────────────┐         ┌──────────────────┐
│ Bindplane   │         │ Transform Agent 1│
│ Server      │────────▶│ (host:port)      │
└─────────────┘         └──────────────────┘
      │                 ┌──────────────────┐
      ├────────────────▶│ Transform Agent 2│
      │                 │ (host:port)      │
      │                 └──────────────────┘
      │                 ┌──────────────────┐
      └────────────────▶│ Transform Agent N│
                        │ (host:port)      │
                        └──────────────────┘

Configuration:
transformAgent:
  enableRemote: true
  remoteAgents:
    - "transform-1.internal:50051"
    - "transform-2.internal:50051"
  tls:
    ca: ["/etc/bindplane/transform-ca.crt"]
    cert: "/etc/bindplane/transform-client.crt"
    key: "/etc/bindplane/transform-client.key"
  skipVerify: false
```

## 9.5 Processor Execution

### 9.5.1 Supported Processors

| Processor | Live Preview Support |
|-----------|---------------------|
| `filter` | ✅ |
| `transform` (OTTL) | ✅ |
| `parse_json` | ✅ |
| `add_fields` | ✅ |
| `batch` | ❌ (stateless preview) |
| `memory_limiter` | ❌ (no-op in preview) |

### 9.5.2 Execution Model

```
PREVIEW EXECUTION
─────────────────

Input:  Sample records (JSON) + Processor config (YAML)

1. Transform Agent parses processor config
2. Creates in-memory OpenTelemetry Collector pipeline:
   Receiver (sample) → Processor(s) → Exporter (capture)
3. Feeds sample records through pipeline
4. Captures output from exporter
5. Returns: transformed records + any errors

Output: Transformed records (same schema as input)
```

### 9.5.3 Sample Data Format

```json
[
  {
    "timestamp": "2026-12-03T10:00:00Z",
    "severity_text": "INFO",
    "body": "User login successful",
    "attributes": {
      "user.id": "12345",
      "source.ip": "192.168.1.100"
    }
  },
  {
    "timestamp": "2026-12-03T10:00:01Z",
    "severity_text": "ERROR",
    "body": "Connection timeout",
    "attributes": {
      "error.code": "ETIMEDOUT",
      "service.name": "api-gateway"
    }
  }
]
```

## 9.6 Configuration

### 9.6.1 Server-Side (bindplane.yaml)

```yaml
transformAgent:
  enableRemote: false                    # --transform-agent-enable-remote
  remoteAgents: []                       # --transform-agent-remote-agents
  transformAgentsFolder: "~/.bindplane/transform-agents"  # --transform-agent-transform-agents-folder
  tls:
    ca: []                               # --transform-agent-tls-ca
    cert: ""                             # --transform-agent-tls-cert
    key: ""                              # --transform-agent-tls-key
    skipVerify: false                    # --transform-agent-tls-skip-verify
```

### 9.6.2 Binary Management

- **Auto-download:** Server fetches correct version on startup
- **Storage:** `--transform-agent-transform-agents-folder`
- **Version:** Matches server version
- **Platform:** Linux AMD64 (server platform)

## 9.7 Failure Scenarios

| Scenario | Impact | Recovery |
|----------|--------|----------|
| Transform Agent binary missing | Live Preview unavailable | Server auto-downloads on next request |
| Agent process crashes | Preview fails | Server restarts agent (local mode) |
| Remote agent unreachable | Preview fails | Health check, retry, failover |
| TLS cert expired | Remote preview fails | Renew certs |
| OTTL compile error | Preview shows error | Fix processor config |
| Sample too large | Timeout/memory error | Limit sample size |

## 9.8 Limitations

| Limitation | Details |
|------------|---------|
| **No batch processor** | Preview is stateless, single-pass |
| **No memory limiter** | No resource constraints in preview |
| **No extension execution** | Only processors tested |
| **Sample size limit** | Large samples may timeout |
| **No secret resolution** | `${SECRET}` placeholders not resolved |
| **Collector parity** | Uses same processor code, but not full collector |

## 9.9 Verification

**Verification: DOCS**  
**Source:** [Bindplane Transform Agent](https://docs.bindplane.com/configuration/bindplane)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1 local mode  
**Tested:** Filter preview, OTTL transform preview  
**Date:** 2026-12-03

**UNVERIFIED:** Remote transform agents, TLS, HA deployment

## 9.10 References

- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [OpenTelemetry Collector Processors](https://opentelemetry.io/docs/collector/configuration/#processors)
- [OTTL (OpenTelemetry Transformation Language)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
- Evidence: `evidence/cli-help/serve-full.txt` (Transform Agent flags)