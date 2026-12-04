# Chapter 31: Legacy Ingestion vs Chronicle API

## 31.1 Introduction

Google SecOps supports two ingestion paths with fundamentally different pipeline eligibility. Understanding the difference is critical for pipeline functionality.

## 31.2 Ingestion Methods Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INGESTION METHOD COMPARISON                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  LEGACY INGESTION                          CHRONICLE API (MODERN)          │
│  ─────────────────────                     ─────────────────────────       │
│  API: unstructuredlogentries.write          API: Chronicle Ingestion API   │
│  Format: Custom JSON                        Format: OTLP (Protobuf)        │
│  Pipeline: ❌ BYPASSED                       Pipeline: ✅ ELIGIBLE           │
│  Auth: Legacy credentials                   Auth: SA JSON, ADC, WIF        │
│  Log Types: Limited                         Log Types: All                 │
│  Deprecation: Scheduled                     Status: Current                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 31.3 Legacy Ingestion Details

### 31.3.1 Legacy API Endpoint

```
POST https://chronicle.googleapis.com/v1alpha/projects/{project}/locations/{region}/instances/{instance}/logTypes/{log_type}/logs:write
```

### 31.3.2 Legacy Credentials (`auth.json`)

```json
{
  "customer_id": "abc123",
  "service_account": "collector@project.iam.gserviceaccount.com",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "project_id": "my-project"
}
```

### 31.3.3 Collector Config (Legacy)

```yaml
exporters:
  google_chronicle:
    # Legacy mode
    auth_file: "/etc/otelcol/auth.json"
    customer_id: "abc123"
    log_type: "CUSTOM_LOG_TYPE"
    # Uses legacy ingestion API
```

### 31.3.4 Pipeline Impact

```
LEGACY INGESTION → PIPELINE
────────────────────────────

Logs sent via legacy API
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    GOOGLE SECOPS BACKEND                            │
│                                                                     │
│  Ingestion API receives logs                                        │
│         │                                                           │
│         ▼                                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  PIPELINE PROCESSING: SKIPPED                                │   │
│  │  (Legacy ingestion bypasses Data Processing Pipeline)        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│         │                                                           │
│         ▼                                                           │
│  Direct to parser → UDM → Storage                                   │
│                                                                     │
│  Result: NO filtering, parsing, enrichment, routing                │
└─────────────────────────────────────────────────────────────────────┘
```

## 31.4 Chronicle API (Modern) Details

### 31.4.1 Modern Ingestion

```
CHRONICLE API (OTLP)
────────────────────

Protocol: OTLP/gRPC or OTLP/HTTP
Endpoint: https://chronicle.googleapis.com (or regional)
Format: OTLP Protobuf
Authentication: Service Account JSON, ADC, WIF
```

### 31.4.2 Collector Config (Modern)

```yaml
exporters:
  google_chronicle:
    # Modern mode (no auth_file)
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    # Authentication: ADC, SA JSON, or WIF
    # Uses Chronicle Ingestion API (OTLP)
```

### 31.4.3 Pipeline Impact

```
CHRONICLE API → PIPELINE
────────────────────────

Logs sent via OTLP to Chronicle API
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    GOOGLE SECOPS BACKEND                            │
│                                                                     │
│  Ingestion API receives logs                                        │
│         │                                                           │
│         ▼                                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  DATA PROCESSING PIPELINE                                    │   │
│  │  ✅ Filter → Parse → Enrich → Route                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│         │                                                           │
│         ▼                                                           │
│  Surviving logs → Parser → UDM → Storage                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 31.5 Migration Path

### 31.5.1 From Legacy to Modern

```
MIGRATION STEPS
───────────────

1. Create service account with Chronicle permissions
2. Update collector config:
   - Remove auth_file
   - Add customer_id, region, project_id
   - Configure authentication (SA JSON/ADC/WIF)
3. Test with sample logs
4. Verify pipeline processing in SecOps UI
5. Monitor for 24-48 hours
5. Remove legacy auth.json
```

### 31.5.2 Configuration Comparison

| Setting | Legacy | Modern |
|---------|--------|--------|
| `auth_file` | Required | Not used |
| `customer_id` | Required | Required |
| `region` | Not used | Required |
| `project_id` | Not used | Required |
| `log_type` | Required | Required |
| Authentication | Legacy credentials | SA JSON / ADC / WIF |
| Pipeline | ❌ Bypassed | ✅ Eligible |

## 31.6 Verification

**Verification: DOCS**  
**Source:** [Google SecOps Data Processing](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1 collector  
**Tested:** Legacy vs modern ingestion, pipeline eligibility  
**Date:** 2026-12-03

**UNVERIFIED:** Full migration from legacy to modern in production

## 31.7 References

- [Google SecOps Data Processing](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline)
- [Chronicle API](https://cloud.google.com/chronicle/docs/reference/rest)
- [Bindplane Google Collector](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- Evidence: `evidence/cli-help/get-help.txt` (destination-types for google_chronicle)