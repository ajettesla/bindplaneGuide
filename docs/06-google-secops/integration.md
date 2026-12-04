# Chapter 30: Google SecOps Integration

## 30.1 Introduction

This chapter covers the complete integration between Bindplane and Google SecOps (formerly Chronicle), including architecture, configuration, and pipeline management.

## 30.2 Integration Architecture

```
BINDPLANE ↔ GOOGLE SECOPS INTEGRATION
──────────────────────────────────────

BINDPLANE SERVER                    GOOGLE CLOUD
─────────────────                   ─────────────
┌─────────────────────┐             ┌─────────────────────────────────────┐
│  Project Settings   │             │  SecOps Instance                    │
│  ▼ Integrations     │             │  ┌─────────────────────────────┐   │
│  ▼ Google SecOps    │────────────▶│  │ Data Processing Pipelines     │   │
│                     │  (API)      │  │  • Filter                     │   │
│  • Customer ID      │             │  │  • Parse                      │   │
│  • Region           │             │  │  • Enrich                     │   │
│  • Project Number   │             │  │  • Route                      │   │
│  • Credentials      │             │  └─────────────────────────────┘   │
└─────────────────────┘             │  ┌─────────────────────────────┐   │
                                    │  │ Parsers                       │   │
                                    │  │  • CIM                        │   │
                                    │  │  • Custom                     │   │
                                    │  └─────────────────────────────┘   │
                                    └─────────────────────────────────────┘
```

## 30.3 Prerequisites

### 30.3.1 Bindplane Side

- Bindplane Project Admin role
- Google SecOps integration enabled in project
- Google Cloud project with SecOps API enabled

### 30.3.2 Google Cloud Side

- SecOps API enabled
- Service account with required permissions
- SecOps instance provisioned

## 30.4 Required IAM Permissions

### 30.4.1 Service Account Roles

| Role | Permissions | Use Case |
|------|-------------|----------|
| `roles/chronicle.admin` | Full SecOps access | Simple setup |
| Custom role | `chronicle.pipelines.*`, `chronicle.parsers.*` | Least privilege |

**Custom Role Definition:**
```yaml
title: "Bindplane SecOps Integration"
permissions:
  - chronicle.pipelines.list
  - chronicle.pipelines.get
  - chronicle.pipelines.create
  - chronicle.pipelines.update
  - chronicle.pipelines.delete
  - chronicle.parsers.list
  - chronicle.parsers.get
  - chronicle.parsers.create
  - chronicle.parsers.update
  - chronicle.parsers.delete
```

## 30.5 Integration Setup

### 30.5.1 In Bindplane UI

1. Navigate to **Project Settings → Integrations**
2. Click **Add Integration → Google SecOps**
3. Fill required fields:
   - **Customer ID**: SecOps customer identifier
   - **Region**: SecOps region (us, europe, asia)
   - **Google Project Number**: GCP project number (not ID)
   - **Credentials**: Service account JSON key
4. Click **Save**

### 30.5.2 Via CLI (if supported)

```bash
# Not directly via CLI - use UI or API
```

## 30.6 Pipeline Management

### 30.6.1 Pipeline Architecture

```
GOOGLE SECOPS PIPELINE
──────────────────────

Ingestion API
     │
     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    DATA PROCESSING PIPELINE                          │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │ FILTER   │──▶│ PARSE    │──▶│ ENRICH   │──▶│ ROUTE    │           │
│  │          │   │          │   │          │   │          │           │
│  │ • Drop   │   │ • CIM    │   │ • GeoIP  │   │ • Log    │           │
│  │ • Mask   │   │ • Custom │   │ • Threat │   │   Type   │           │
│  │ • Sample │   │ • Regex  │   │   Intel  │   │ • Namespace│          │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘           │
└─────────────────────────────────────────────────────────────────────┘
     │
     ▼
Parser → UDM Events → Searchable Storage
```

### 30.6.2 Pipeline Configuration (Bindplane UI)

1. **Select Stream**: Choose log type (e.g., `CUSTOM_LOG_TYPE`)
2. **Add Processors**: Drag and drop filter, parse, enrich, route
3. **Order Processors**: Filter → Parse → Enrich → Route
4. **Test with Samples**: Paste sample logs, verify output
5. **Rollout**: Deploy to SecOps

### 30.6.3 Processor Types

| Processor | Purpose | Example |
|-----------|---------|---------|
| **Filter** | Drop/mask records | Drop DEBUG, mask PII |
| **Parse** | Structure unstructured | CIM, regex, JSON |
| **Enrich** | Add context | GeoIP, threat intel |
| **Route** | Send to log type/namespace | Route to `FIREWALL` type |

## 30.7 Collector-to-SecOps Configuration

### 30.7.1 Destination Config

```yaml
# Bindplane Destination
name: "secops-prod"
type: "google_chronicle"
config:
  customer_id: "abc123xyz"
  region: "us"
  project_id: "my-gcp-project"
  log_type: "CUSTOM_LOG_TYPE"
  # Auth: ADC, SA JSON, or WIF
```

### 30.7.2 Collector Pipeline

```yaml
service:
  pipelines:
    logs:
      receivers: [file, syslog, windows_event_log]
      processors: [memory_limiter, filter, batch]
      exporters: [google_chronicle]
```

## 30.8 Log Types and Ingestion

### 30.8.1 Supported Log Types

| Log Type | Description | Pipeline Eligible |
|----------|-------------|-------------------|
| `CUSTOM_LOG_TYPE` | Custom schema | ✅ |
| `FIREWALL` | Network firewall logs | ✅ |
| `DNS` | DNS query logs | ✅ |
| `PROXY` | Web proxy logs | ✅ |
| `WINDOWS` | Windows Event Logs | ✅ |
| `LINUX` | Linux syslog | ✅ |
| `OFFICE_365` | Office 365 audit | ✅ |
| `AWS_CLOUDTRAIL` | AWS API calls | ✅ |

### 30.8.2 Ingestion Methods

| Method | Pipeline Eligible | Description |
|--------|-------------------|-------------|
| **Chronicle API (OTLP)** | ✅ | Modern, recommended |
| **Legacy Ingestion API** | ❌ | `unstructuredlogentries.write` |
| **Feed** | Depends | SecOps-managed feeds |
| **Cloud-Native** | Depends | GCP service logs |

## 30.9 Pipeline Testing

### 30.9.1 Sample Testing

```bash
# In Bindplane UI → Integrations → Google SecOps → Pipelines
# 1. Select pipeline
# 2. Click "Test"
# 3. Paste sample log
# 4. View parsed output
# 5. Verify UDM fields
```

### 30.9.2 Sample Log

```json
{
  "timestamp": "2026-12-03T10:00:00Z",
  "message": "User login successful from 192.168.1.100",
  "user": "john.doe",
  "src_ip": "192.168.1.100"
}
```

## 30.10 Edition Gates

| Feature | Google Edition | Enterprise Google Edition |
|---------|---------------|--------------------------|
| Basic regex filter | ✅ | ✅ |
| Advanced conditional filters | ❌ | ✅ |
| Sampling | ❌ | ✅ |
| Duplicate removal | ❌ | ✅ |
| PII masking | ❌ | ✅ |
| SIEM migration routing | ❌ | ✅ |
| SecOps Enterprise+ required | No | Yes |

## 30.10 Verification

**Verification: DOCS**  
**Source:** [Google SecOps Integration](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.105.1 + SecOps  
**Tested:** Integration setup, pipeline creation, log delivery  
**Date:** 2026-12-03

**UNVERIFIED:** Advanced pipeline features, SecOps Enterprise+ features

## 30.11 References

- [Google Collector Deployment](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- [Google SecOps Data Processing](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline)
- [SecOps Editions](https://cloud.google.com/chronicle/docs/editions)
- Evidence: `evidence/cli-help/get-help.txt` (destination-types for google_chronicle)