# Chapter 42: Rollouts

## 42.1 Introduction

Rollouts manage the deployment of configuration revisions to target collectors. They provide controlled, observable, and reversible configuration delivery.

## 42.1 Rollout Types

### 42.1.1 Standard Rollout

```
STANDARD ROLLOUT
────────────────

Automatic batching: 10% → 25% → 50% → 100%
- No manual approval needed
- Continuous deployment
- Best for: Non-critical changes, homogeneous fleets
```

### 42.1.2 Progressive Rollout

```
PROGRESSIVE ROLLOUT
───────────────────

Defined stages with approval gates:
Stage 1: 5%   (Canary)
Stage 2: 20%  (Early adopters)
Stage 3: 50%  (Majority)
Stage 4: 100% (Full deployment)

Each stage requires manual approval via `rollout update --stage N`
Best for: Critical changes, compliance, heterogeneous fleets
```

## 42.2 Rollout Commands

### 42.2.1 Start Rollout

```bash
# Standard rollout
bindplane rollout start my-config --fleet production-fleet --profile admin

# Progressive rollout
bindplane rollout start my-config --fleet production-fleet --progressive --profile admin
```

### 42.2.2 Monitor Rollout

```bash
# Real-time monitoring
bindplane rollout status my-config --watch --profile admin

# Single status check
bindplane rollout status my-config --profile admin
```

**Status Output:**
```
ROLLOUT STATUS: my-config
Phase: IN_PROGRESS
Progress: 45/100 collectors (45%)
Current Batch: 50%
Stage: 2/4 (Progressive)

COLLECTOR STATUS:
  configured: 45
  configuring: 5
  pending: 50
  failed: 0
```

### 42.2.3 Control Rollout

```bash
# Pause
bindplane rollout pause my-config --profile admin

# Resume
bindplane rollout resume my-config --profile admin

# Advance progressive stage
bindplane rollout update my-config --stage 3 --profile admin
```

## 42.3 Collector States During Rollout

| State | Meaning |
|-------|---------|
| `pending` | Not yet targeted |
| `configuring` | Received config, applying |
| `configured` | Successfully applied |
| `failed` | Config apply failed |
| `offline` | Collector disconnected |

## 42.4 Rollout Targeting

### 42.4.1 Fleet Targeting

```bash
# Target specific fleet
bindplane rollout start my-config --fleet production-fleet --profile admin
```

### 42.4.2 Label Selector Targeting

```bash
# Target by labels (if supported)
bindplane rollout start my-config --selector "env=production,tier=frontend" --profile admin
```

### 42.4.3 Direct Collector Targeting

```bash
# Target specific collectors (if supported)
bindplane rollout start my-config --agents agent-1,agent-2,agent-3 --profile admin
```

## 42.5 Rollout Internals

### 42.5.1 Rollout Process

```
ROLLOUT EXECUTION
─────────────────

1. Admin: rollout start
2. Server: Create rollout record in PostgreSQL
3. Server: Compute target collectors (fleet matching)
4. Server: For each target batch:
   a. Send EffectiveConfig via OpAMP
   b. Wait for EffectiveConfigReport
   c. Update collector status
   d. Progress to next batch
5. Server: Mark rollout complete
```

### 42.5.2 Batch Sizing (Standard)

| Batch | Percentage | Typical Use |
|-------|------------|-------------|
| 1 | 10% | Canary |
| 2 | 25% | Early |
| 3 | 50% | Majority |
| 4 | 100% | Full |

### 42.5.3 Collector Rebalancing

```yaml
# Server config
agents:
  rebalance-interval: "1h"
  rebalance-percentage: 10
  rebalance-jitter: 20
```

## 42.6 Failure Handling

### 42.6.1 Collector Failure

```
FAILURE HANDLING
────────────────

Collector fails config apply:
1. Collector sends EffectiveConfigReport: failed
2. Server marks collector: failed
3. Rollout continues with other collectors
4. Admin investigates:
   - bindplane get agents --profile admin
   - Check collector logs
   - Fix config or collector issue
5. Admin can retry:
   - Re-rollout (new rollout)
   - Or manual config push
```

### 42.6.2 Rollout Failure

```bash
# Check failed collectors
bindplane get agents --profile admin -o json | \
  jq -r '.[] | select(.rollout_status == "failed") | .id'

# Common causes:
# - Config validation error
# - Missing processor in collector version
# - Destination credential invalid
# - Collector offline
```

### 42.6.3 Rollout Timeout

```bash
# Rollouts don't have explicit timeout
# But stalled rollouts can be:
bindplane rollout pause my-config --profile admin
# Investigate, then:
bindplane rollout resume my-config --profile admin
```

## 42.7 Verification

**Verification: DOCS**  
**Source:** [Bindplane CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Standard rollout, progressive rollout, pause/resume, failure handling  
**Date:** 2026-12-03

**UNVERIFIED:** Progressive rollout stage approvals, K8s workload rollouts

## 42.8 References

- [CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)
- [Core Concepts](https://docs.bindplane.com/core-concepts)
- [Rollouts](https://docs.bindplane.com/cli-and-api/cli/reference)
- Evidence: `evidence/cli-help/rollout-help.txt`