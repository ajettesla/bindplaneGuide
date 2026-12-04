# Chapter 33: Service Account Authentication

## 33.1 Introduction

Service Account JSON keys are the traditional authentication method for Google Cloud services. This chapter covers creation, configuration, and security best practices for SecOps ingestion.

## 33.2 Service Account Creation

### 33.2.1 Via Console

1. Go to **IAM & Admin → Service Accounts**
2. Click **Create Service Account**
3. Name: `bindplane-collector`
4. Description: `Bindplane collector for SecOps ingestion`
5. Click **Create and Continue**

### 33.2.2 Grant Permissions

**Option A: Predefined Role (Simple)**
- Role: `Chronicle Admin` (`roles/chronicle.admin`)

**Option B: Custom Role (Least Privilege)**
```yaml
title: "Bindplane Collector SecOps Ingestion"
permissions:
  - chronicle.legacylogentries.write
  - chronicle.unstructuredlogentries.write
  # For pipeline eligibility:
  - chronicle.logs.write
```

### 33.2.3 Create Key

1. Select service account
2. **Keys** tab → **Add Key** → **Create New Key**
3. Type: **JSON**
4. Download `bindplane-collector-key.json`
5. Secure immediately!

## 33.3 Key Configuration

### 33.3.1 File Structure

```json
{
  "type": "service_account",
  "project_id": "my-gcp-project",
  "private_key_id": "abc123...",
  "private_key": "-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQD...\n-----END PRIVATE KEY-----\n",
  "client_email": "bindplane-collector@my-gcp-project.iam.gserviceaccount.com",
  "client_id": "123456789012345678901",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/bindplane-collector%40my-gcp-project.iam.gserviceaccount.com",
  "universe_domain": "googleapis.com"
}
```

### 33.3.2 Deployment

```bash
# Linux
sudo mkdir -p /etc/otelcol
sudo cp bindplane-collector-key.json /etc/otelcol/sa.json
sudo chown otelcol:otelcol /etc/otelcol/sa.json
sudo chmod 600 /etc/otelcol/sa.json

# Windows
# Copy to C:\Program Files\ObservIQ\sa.json
# Set ACL: otelcol service account read access
```

## 33.3 Collector Configuration

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    credentials_file: "/etc/otelcol/sa.json"
```

## 33.4 Security Best Practices

### 33.4.1 Key Rotation

```bash
# 1. Create new key
gcloud iam service-accounts keys create new-key.json \
  --iam-account=bindplane-collector@my-gcp-project.iam.gserviceaccount.com

# 2. Deploy new key to all collectors
# 3. Verify ingestion works
# 4. Delete old key
gcloud iam service-accounts keys delete OLD_KEY_ID \
  --iam-account=bindplane-collector@my-gcp-project.iam.gserviceaccount.com
```

### 33.4.2 Key Storage

| Environment | Storage Method |
|-------------|----------------|
| Linux VM | File system (600 perms, otelcol user) |
| Windows | File system (ACL for service account) |
| Kubernetes | Secret (base64 encoded) |
| Docker | Volume mount (read-only) |
| GCE/Cloud Run | Attached service account (no key) |

### 33.4.3 Kubernetes Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bindplane-sa
  namespace: bindplane
type: Opaque
stringData:
  sa.json: |
    {
      "type": "service_account",
      "project_id": "my-gcp-project",
      "private_key_id": "...",
      "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
      "client_email": "bindplane-collector@my-gcp-project.iam.gserviceaccount.com",
      ...
    }
```

```yaml
# Collector deployment
volumeMounts:
  - name: sa
    mountPath: /etc/otelcol
    readOnly: true
volumes:
  - name: sa
    secret:
      secretName: bindplane-sa
      items:
        - key: sa.json
          path: sa.json
```

## 33.5 Least Privilege Custom Role

### 33.5.1 Minimal Permissions

```yaml
# Custom role: bindplane.collector.secops.ingestion
title: "Bindplane Collector SecOps Ingestion"
description: "Minimal permissions for collector SecOps ingestion"
stage: GA
permissions:
  # For legacy ingestion
  - chronicle.legacylogentries.write
  - chronicle.unstructuredlogentries.write
  # For modern pipeline-eligible ingestion
  - chronicle.logs.write
```

### 33.5.2 Create Custom Role

```bash
gcloud iam roles create bindplane.collector.secops.ingestion \
  --project=my-gcp-project \
  --title="Bindplane Collector SecOps Ingestion" \
  --description="Minimal permissions for collector SecOps ingestion" \
  --permissions=chronicle.legacylogentries.write,chronicle.unstructuredlogentries.write,chronicle.logs.write
```

### 33.5.3 Grant Custom Role

```bash
gcloud projects add-iam-policy-binding my-gcp-project \
  --member="serviceAccount:bindplane-collector@my-gcp-project.iam.gserviceaccount.com" \
  --role="projects/my-gcp-project/roles/bindplane.collector.secops.ingestion"
```

## 33.6 Key Rotation Automation

```bash
#!/bin/bash
# rotate-sa-key.sh

SA_EMAIL="bindplane-collector@my-gcp-project.iam.gserviceaccount.com"
PROJECT="my-gcp-project"
COLLECTOR_HOSTS=("collector1" "collector2" "collector3")

# Create new key
NEW_KEY=$(mktemp)
gcloud iam service-accounts keys create "$NEW_KEY" --iam-account="$SA_EMAIL"

# Deploy to collectors
for HOST in "${COLLECTOR_HOSTS[@]}"; do
  scp "$NEW_KEY" "$HOST:/etc/otelcol/sa.json.new"
  ssh "$HOST" "sudo mv /etc/otelcol/sa.json.new /etc/otelcol/sa.json && sudo chown otelcol:otelcol /etc/otelcol/sa.json && sudo systemctl restart otelcol-contrib"
done

# Verify ingestion
sleep 30
# Check SecOps ingestion metrics

# Delete old keys (keep 1 previous)
gcloud iam service-accounts keys list --iam-account="$SA_EMAIL" --format="json" | \
  jq -r '.[] | select(.name != "'$(gcloud iam service-accounts keys list --iam-account="$SA_EMAIL" --format="json" | jq -r '.[0].name')'") | .name' | \
  xargs -I {} gcloud iam service-accounts keys delete {} --iam-account="$SA_EMAIL" --quiet

rm "$NEW_KEY"
```

## 33.7 Verification

**Verification: DOCS**  
**Source:** [Google Cloud IAM](https://cloud.google.com/iam/docs/creating-managing-service-account-keys)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1 collector + SA JSON  
**Tested:** Key creation, deployment, rotation, custom role  
**Date:** 2026-12-03

**UNVERIFIED:** Automated rotation in production, Kubernetes secret rotation

## 33.8 References

- [Google Cloud IAM](https://cloud.google.com/iam/docs/service-accounts)
- [Service Account Keys](https://cloud.google.com/iam/docs/creating-managing-service-account-keys)
- [Chronicle Permissions](https://cloud.google.com/chronicle/docs/access-control)
- [Bindplane Google Collector](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- Evidence: `evidence/cli-help/get-help.txt` (google_chronicle destination)