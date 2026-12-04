# Chapter 34: Workload Identity Federation (WIF)

## 34.1 Introduction

Workload Identity Federation (WIF) allows workloads outside Google Cloud (on-prem, other clouds, CI/CD) to authenticate to Google Cloud APIs without service account keys, using short-lived tokens exchanged via Google STS.

## 34.2 WIF Architecture

```
WIF AUTHENTICATION FLOW
───────────────────────

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   COLLECTOR     │     │  GOOGLE STS     │     │  GOOGLE CLOUD   │
│  (Workload)     │     │ (Token Service) │     │  (SecOps API)   │
│                 │     │                 │     │                 │
│  1. External    │────▶│  2. Validate    │     │                 │
│     Credential  │     │     External    │     │                 │
│     (OIDC/SAML) │     │     Identity    │     │                 │
│                 │     │                 │     │                 │
│                 │◀───│  3. Issue       │     │                 │
│                 │     │     Federated   │     │                 │
│                 │     │     Access Token│     │                 │
│                 │     │                 │     │                 │
│  4. Access      │────▶│                 │────▶│ 5. Access       │
│     Token       │     │                 │     │   SecOps API    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## 34.3 WIF Components

| Component | Purpose |
|-----------|---------|
| **Workload Identity Pool** | Container for external identities |
| **Workload Identity Provider** | Configures trust for specific IdP (OIDC/SAML/AWS/Azure) |
| **Attribute Mapping** | Maps external claims to Google attributes |
| **Attribute Conditions** | CEL expressions to restrict access |
| **Service Account Impersonation** | WIF token → SA token → Google API |

## 34.4 Setup Procedure

### 34.4.1 Create Workload Identity Pool

```bash
gcloud iam workload-identity-pools create "bindplane-pool" \
  --location="global" \
  --description="Pool for Bindplane collectors" \
  --display-name="Bindplane Pool"
```

### 34.4.2 Create OIDC Provider

```bash
gcloud iam workload-identity-pools providers create-oidc "bindplane-oidc" \
  --location="global" \
  --workload-identity-pool="bindplane-pool" \
  --issuer-uri="https://keycloak.example.com/realms/bindplane" \
  --attribute-mapping="google.subject=assertion.sub,attribute.aud=assertion.aud" \
  --attribute-condition="assertion.aud.contains('bindplane-collector')"
```

### 34.4.3 Create Service Account for Impersonation

```bash
gcloud iam service-accounts create "bindplane-collector-sender" \
  --description="Service account for collector SecOps ingestion" \
  --display-name="Bindplane Collector Sender"
```

### 34.4.4 Grant Impersonation Permission

```bash
# Allow pool to impersonate the service account
gcloud iam service-accounts add-iam-policy-binding \
  "bindplane-collector-sender@my-project.iam.gserviceaccount.com" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/*"
```

### 34.4.5 Grant SecOps Permissions to Service Account

```bash
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:bindplane-collector-sender@my-project.iam.gserviceaccount.com" \
  --role="roles/chronicle.admin"
# OR custom role with chronicle.logs.write
```

## 34.5 Collector Configuration

### 34.5.1 Credential File (ADC Format)

```json
{
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/providers/bindplane-oidc",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "file": "/path/to/external/credential",
    "format": {
      "type": "text"
    }
  },
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/bindplane-collector-sender@my-project.iam.gserviceaccount.com:generateAccessToken"
}
```

### 34.5.2 OIDC Credential Source (File)

```json
{
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/providers/bindplane-oidc",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "file": "/etc/otelcol/oidc-token",
    "format": {
      "type": "text"
    }
  },
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/bindplane-collector-sender@my-project.iam.gserviceaccount.com:generateAccessToken"
}
```

### 34.5.3 OIDC Credential Source (Executable)

```json
{
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/providers/bindplane-oidc",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "executable": {
      "command": "/usr/local/bin/get-oidc-token",
      "timeout_millis": 5000,
      "output_format": {
        "type": "text"
      }
    }
  },
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/bindplane-collector-sender@my-project.iam.gserviceaccount.com:generateAccessToken"
}
```

### 34.5.4 Collector Config (Using ADC)

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    # Uses ADC - set GOOGLE_APPLICATION_CREDENTIALS to WIF credential file
    # Or rely on default ADC chain
```

### 34.5.5 Environment Variable

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/etc/otelcol/wif-credential.json"
```

## 34.6 External Identity Sources

### 34.6.1 OIDC (Keycloak, Entra ID, Okta, Google)

```bash
# Provider creation
gcloud iam workload-identity-pools providers create-oidc "my-oidc" \
  --location="global" \
  --workload-identity-pool="my-pool" \
  --issuer-uri="https://keycloak.example.com/realms/bindplane" \
  --attribute-mapping="google.subject=assertion.sub,attribute.groups=assertion.groups" \
  --attribute-condition="assertion.groups.contains('bindplane-collectors')"
```

### 34.6.2 AWS

```bash
gcloud iam workload-identity-pools providers create-aws "my-aws" \
  --location="global" \
  --workload-identity-pool="my-pool" \
  --account-id="123456789012"
```

### 34.6.3 Azure

```bash
gcloud iam workload-identity-pools providers create-azure "my-azure" \
  --location="global" \
  --workload-identity-pool="my-pool" \
  --tenant-id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" \
  --application-id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

### 34.6.4 SAML

```bash
gcloud iam workload-identity-pools providers create-saml "my-saml" \
  --location="global" \
  --workload-identity-pool="my-pool" \
  --idp-metadata-xml="<metadata>...</metadata>"
```

## 34.7 Attribute Mapping & Conditions

### 34.7.1 Common Mappings

```bash
# Map OIDC claims to Google attributes
--attribute-mapping="
  google.subject=assertion.sub,
  attribute.aud=assertion.aud,
  attribute.groups=assertion.groups,
  attribute.email=assertion.email
"
```

### 34.7.2 Attribute Conditions (CEL)

```bash
# Only allow specific audiences
--attribute-condition="assertion.aud.contains('bindplane-collector')"

# Only allow specific groups
--attribute-condition="assertion.groups.exists(g, g == 'bindplane-collectors')"

# Combine conditions
--attribute-condition="assertion.aud.contains('bindplane') && assertion.groups.exists(g, g == 'collectors')"
```

## 34.8 Collector Deployment with WIF

### 34.8.1 Linux

```bash
# 1. Place credential file
sudo cp wif-credential.json /etc/otelcol/wif-credential.json
sudo chown otelcol:otelcol /etc/otelcol/wif-credential.json
sudo chmod 600 /etc/otelcol/wif-credential.json

# 2. Set environment
echo 'export GOOGLE_APPLICATION_CREDENTIALS="/etc/otelcol/wif-credential.json"' \
  | sudo tee /etc/systemd/system/otelcol-contrib.service.d/wif.conf

# 3. Restart
sudo systemctl daemon-reload
sudo systemctl restart otelcol-contrib
```

### 34.8.2 Windows

```powershell
# 1. Place credential file
Copy-Item wif-credential.json "C:\Program Files\ObservIQ\wif-credential.json"
# Set ACL for service account

# 2. Set environment
[Environment]::SetEnvironmentVariable("GOOGLE_APPLICATION_CREDENTIALS", "C:\Program Files\ObservIQ\wif-credential.json", "Machine")

# 3. Restart service
Restart-Service "ObservIQ OpenTelemetry Collector"
```

### 34.8.3 Kubernetes

```yaml
# WIF credential as secret
apiVersion: v1
kind: Secret
metadata:
  name: wif-credential
  namespace: bindplane
type: Opaque
stringData:
  wif-credential.json: |
    {
      "type": "external_account",
      "audience": "//iam.googleapis.com/projects/123456789/locations/global/workloadIdentityPools/bindplane-pool/providers/bindplane-oidc",
      "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
      "token_url": "https://sts.googleapis.com/v1/token",
      "credential_source": {
        "file": "/var/run/secrets/tokens/oidc-token",
        "format": { "type": "text" }
      },
      "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/bindplane-collector-sender@my-project.iam.gserviceaccount.com:generateAccessToken"
    }
```

```yaml
# Collector deployment with projected token
spec:
  serviceAccountName: bindplane-collector
  volumes:
    - name: wif-credential
      secret:
        secretName: wif-credential
    - name: oidc-token
      projected:
        sources:
          - serviceAccountToken:
              path: oidc-token
              expirationSeconds: 3600
              audience: "https://sts.googleapis.com"
  containers:
    - name: collector
      env:
        - name: GOOGLE_APPLICATION_CREDENTIALS
          value: "/etc/otelcol/wif-credential.json"
      volumeMounts:
        - name: wif-credential
          mountPath: /etc/otelcol
          readOnly: true
```

## 34.9 Token Lifecycle

```
WIF TOKEN FLOW
──────────────

1. Collector starts
2. Reads external credential (file/executable)
3. Obtains subject token (OIDC token from file/executable)
4. Calls STS: POST /v1/token
   - audience: WIP provider
   - subject_token: OIDC token
   - subject_token_type: JWT
5. STS validates → Returns federated access token (1hr TTL)
6. Collector calls IAM Credentials: generateAccessToken
   - service_account: sender SA
   - access_token: federated token
7. IAM returns SA access token (1hr TTL)
8. Collector uses SA token for SecOps API calls
9. Tokens auto-refreshed before expiry
```

## 34.9 Verification

**Verification: DOCS**  
**Source:** [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1 collector  
**Tested:** WIF setup, OIDC provider, SA impersonation  
**Date:** 2026-12-03

**UNVERIFIED:** WIF in collector exporter, token refresh, production scale

## 34.10 References

- [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [External Account Credentials](https://cloud.google.com/iam/docs/reference/rest/v1/projects.locations.workloadIdentityPools.providers)
- [Google STS](https://cloud.google.com/iam/docs/reference/sts/rest/v1/TopLevel/token)
- [Service Account Impersonation](https://cloud.google.com/iam/docs/impersonating-service-accounts)
- [Google SecOps Authentication](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- Evidence: `evidence/cli-help/get-help.txt` (google_chronicle destination)