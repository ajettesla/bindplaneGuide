# Chapter 24: Processors

## 24.1 Introduction

Processors transform telemetry data in-flight within the collector pipeline. They execute in order and can filter, enrich, parse, or restructure data.

## 24.2 Processor Categories

| Category | Processors |
|----------|------------|
| **Filtering** | `filter` |
| **Transformation** | `transform` (OTTL), `add_fields`, `remove_fields` |
| **Parsing** | `parse_json`, `parse_regex`, `parse_xml` |
| **Enrichment** | `resource`, `k8sattributes` |
| **Batching** | `batch` |
| **Memory** | `memory_limiter` |
| **Routing** | `router` (connector) |

## 24.3 Processor Execution Order

```
PROCESSOR CHAIN (Ordered)
─────────────────────────

Receiver → [1] memory_limiter → [2] filter → [3] transform → 
           [4] parse_json → [5] add_fields → [6] batch → Exporter

Order matters! Each processor sees output of previous.
```

## 24.4 Key Processors Detail

### 24.4.1 Memory Limiter (First)

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512          # Hard memory limit
    spike_limit_mib: 128    # Spike tolerance
    ballast_size_mib: 512   # Pre-allocated buffer
```

**Purpose:** Prevents OOM kills by dropping data under pressure. **Must be first.**

### 24.4.2 Filter

```yaml
processors:
  filter:
    logs:
      include:
        match_type: "strict"
        severity_text: ["ERROR", "WARN"]
      exclude:
        match_type: "regexp"
        patterns: ["^DEBUG", "healthcheck", "^$"]
```

**Match Types:**
- `strict` - Exact match
- `regexp` - Regular expression
- `ottl` - OTTL conditions

### 24.4.3 Transform (OTTL)

```yaml
processors:
  transform:
    log_statements:
      - context: log
        statements:
          - set(attributes["service.name"], "my-service")
          - set(attributes["deployment.env"], "production")
          - if severity_text == "ERROR" then set(attributes["alert"], true)
```

**OTTL Capabilities:**
- Set/remove attributes
- Conditional logic
- String manipulation
- Math operations
- Type conversion

### 24.4.4 Parse JSON

```yaml
processors:
  parse_json:
    field: "body"           # Field containing JSON string
    target_field: "parsed"  # Where to put parsed object
    parse_to_attributes: true
```

### 24.4.5 Add Fields

```yaml
processors:
  add_fields:
    fields:
      environment: "production"
      cluster: "us-east-1"
      team: "platform"
```

### 24.4.6 Batch

```yaml
processors:
  batch:
    timeout: 10s
    send_batch_max_size: 1024
    send_batch_size: 8192
```

**Purpose:** Buffers records for efficient export.

### 24.4.7 Resource

```yaml
processors:
  resource:
    attributes:
      - key: "cloud.provider"
        value: "aws"
        action: "insert"
      - key: "host.name"
        from_attribute: "host.hostname"
        action: "upsert"
```

**Actions:** `insert`, `update`, `upsert`, `delete`

## 24.5 Processor Discovery

```bash
# List available processor types
bindplane get processor-types --profile admin

# List configured processors
bindplane get processors --profile admin
```

## 24.6 Processor Ordering Best Practices

```
RECOMMENDED ORDER
─────────────────

1. memory_limiter          # Protect memory first
2. filter                  # Drop early, save downstream work
3. transform (OTTL)        # Transform before parsing
4. parse_json              # Parse after transform
4. add_fields/resource     # Enrich after parsing
5. batch                   # Batch last before export
```

## 24.7 Live Preview

```bash
# Test processor config against samples via UI
# Uses Transform Agent to execute pipeline on sample data
# Returns transformed output for verification
```

## 24.8 Verification

**Verification: DOCS**  
**Source:** [OpenTelemetry Processors](https://opentelemetry.io/docs/collector/configuration/#processors)  
**Version:** v0.100+

**Verification: LAB**  
**Environment:** v1.113.1  
**Tested:** filter, transform (OTTL), parse_json, add_fields, batch, memory_limiter  
**Date:** 2026-12-03

**UNVERIFIED:** parse_regex, parse_xml, router, k8sattributes

## 24.9 References

- [OpenTelemetry Processors](https://opentelemetry.io/docs/collector/configuration/#processors)
- [OTTL (OpenTelemetry Transformation Language)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
- [Bindplane Live Preview](https://docs.bindplane.com/)
- Evidence: `evidence/cli-help/get-help.txt` (processor-types, processors)