---
name: cloud-run-ambient-express-links
metadata:
  version: "1.0.0"
  publisher: custom-org
  category: Serverless
description: >-
  Configures, migrates, verifies, and troubleshoots Google Cloud Run Ambient
  Networking and Express Links for authenticated service-to-service calls
  between Cloud Run services without OIDC token boilerplate or Cloud Service
  Mesh. Use when enabling ambient networking (--ambient-networking,
  --ambient-scope), creating or inspecting Express Links
  (gcloud beta network-services express-links), removing manual metadata-server
  OIDC token code from a calling Cloud Run service, or diagnosing silent
  routing failures or 403 errors on Express Links. Don't use for GKE
  networking, Cloud Run Jobs/Worker Pools/Instances, or Agent Gateway on
  Cloud Run (which requires regional scope).
---

# Cloud Run Ambient Networking & Express Links

Cloud Run **Ambient Networking** runs a Google-managed Envoy sidecar inside
each second-generation Cloud Run service container instance. **Express Links**
build on Ambient Networking so a source Cloud Run service can call an
IAM-protected destination Cloud Run service in the **same project and region**
over **plain `http://`** — the sidecar automatically intercepts the request,
fetches an OIDC ID token for the source service account, injects it into the
`Authorization` header, and forwards the request over HTTPS (one-way TLS).

## Critical Rules & Gotchas (Read Before Generating Commands or Code)

1. **Scope MUST be `global` for Express Links:**
   - `--ambient-networking` defaults to `regional` scope if `--ambient-scope` is omitted.
   - **Express Links ONLY support `global` scope.** If the source service uses `regional` scope, `express-links create` still succeeds, **but traffic is silently NOT routed.**
   - Always pass `--ambient-networking --ambient-scope=global` on the source service (or YAML annotations `run.googleapis.com/ambient-networking: 'true'` and `run.googleapis.com/ambient-scope: global`).
   - Conversely, **Agent Gateway on Cloud Run** ONLY supports `regional` scope — you **cannot** combine Express Links and Agent Gateway on the same source service.

2. **Mandatory Source Service Identity Roles (Silent Failure If Missing):**
   - Unlike Cloud Service Mesh, a Cloud Run service with `--ambient-networking` **still deploys successfully** when IAM roles are missing, and Express Links silently fail at runtime.
   - The **source service's runtime service account** MUST have:
     - `roles/trafficdirector.client` (project-level)
     - `roles/cloudtrace.agent` (project-level)
     - `roles/run.invoker` on the **destination** Cloud Run service.

3. **Required APIs:**
   - Enable `run.googleapis.com`, `networkservices.googleapis.com`, and `trafficdirector.googleapis.com`.

4. **Plain HTTP & No Manual `Authorization` Header in App Code:**
   - Remove all manual OIDC metadata-server token fetching (`google.oauth2.id_token`, `fetch_id_token`, etc.) from the calling application.
   - Send requests over **plain `http://`** (never `https://`) to either the destination's **deterministic URL** or the custom hostname configured via `--matches-hostname`.
   - **Never attach an `Authorization` header** in the calling code: if an outbound request already contains an `Authorization` header, the Express Link forwards it unchanged and **skips OIDC token injection**. Automatic injection into `X-Serverless-Authorization` is not supported.

5. **Custom Hostname (`--matches-hostname`) Semantics:**
   - Pass the hostname **without a scheme** (e.g., `--matches-hostname="my-backend"`), then call `http://my-backend` from the source app.
   - Specifying `--matches-hostname` **replaces** matching on the deterministic URL (it does not add to it).
   - If the destination service has no deterministic URL (combined service name + project number > 63 chars), `--matches-hostname` is **mandatory** or creation fails with `Cloud Run Service name is too long`.

6. **Creation Order, Project Number URI, Immutability & Default URL Rules:**
   - Both source and destination Cloud Run **services** MUST exist before creating the Express Link.
   - Prefer the **numeric `PROJECT_NUMBER`** (e.g., `//run.googleapis.com/projects/123456789012/...`) in `--source-services` and `--destination-services` to avoid Traffic Director VHDS project-ID vs. project-number mismatches.
   - The destination service MUST keep its **default `run.app` URL enabled**, even when using `--matches-hostname`.
   - Requests to a destination's **non-deterministic URL** are not intercepted and fail with `403 Forbidden`.
   - `gcloud beta network-services express-links update` **only updates `--description`**. To change source, destination, or `--matches-hostname`, you must **delete and recreate** the Express Link.
   - Allow up to **2 minutes** after creation for routing config to propagate to running source instances.

## Step-by-Step Setup Workflow

### Step 1: Enable Required APIs
```bash
gcloud services enable \
  run.googleapis.com \
  networkservices.googleapis.com \
  trafficdirector.googleapis.com \
  --project=PROJECT_ID
```

### Step 2: Grant Source Service Account Roles
```bash
# Required for ambient sidecar control plane & telemetry
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SOURCE_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/trafficdirector.client"

gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SOURCE_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/cloudtrace.agent"

# Required for data-plane IAM auth to the destination service
gcloud run services add-iam-policy-binding DESTINATION_SERVICE \
  --project=PROJECT_ID \
  --region=REGION \
  --member="serviceAccount:SOURCE_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/run.invoker"
```

### Step 3: Deploy Destination (IAM-Protected) & Source (`global` Ambient Scope)
```bash
# Destination: IAM-protected, default run.app URL enabled
gcloud run deploy DESTINATION_SERVICE \
  --project=PROJECT_ID \
  --region=REGION \
  --no-allow-unauthenticated \
  --image=DEST_IMAGE

# Source: Gen2 (default) with global ambient networking scope
gcloud beta run deploy SOURCE_SERVICE \
  --project=PROJECT_ID \
  --region=REGION \
  --service-account="SOURCE_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --ambient-networking \
  --ambient-scope=global \
  --image=SOURCE_IMAGE
```

### Step 4: Create the Express Link (`--location=global`)
```bash
gcloud beta network-services express-links create EXPRESS_LINK_NAME \
  --project=PROJECT_ID \
  --location=global \
  --source-services=//run.googleapis.com/projects/PROJECT_ID/locations/REGION/services/SOURCE_SERVICE \
  --destination-services=//run.googleapis.com/projects/PROJECT_ID/locations/REGION/services/DESTINATION_SERVICE \
  --matches-hostname="CUSTOM_HOSTNAME"
```
*(Omit `--matches-hostname` only if you intentionally want to call the destination's deterministic URL directly over `http://`.)*

### Step 5: Verify Full Express Link Status
```bash
# Basic config
gcloud beta network-services express-links describe EXPRESS_LINK_NAME \
  --project=PROJECT_ID \
  --location=global

# Full status (connectionStatus & cloudRunSourceInfo) — keep single quotes and trailing #
gcloud beta network-services express-links describe 'EXPRESS_LINK_NAME?view=EXPRESS_LINK_VIEW_FULL#' \
  --project=PROJECT_ID \
  --location=global
```

## Network Path Reminder
Express Links handle OIDC injection and routing, **not** VPC reachability:
- Destination ingress = `all`: no VPC/egress config required on source.
- Destination ingress = `internal` or `internal-and-cloud-load-balancing`: route source outbound traffic through an authorized VPC using **Direct VPC egress** or a Serverless VPC Access connector with **Private Google Access** enabled.

## Reference Guides
- For complete incompatibility matrix and troubleshooting checklist, read [limitations-and-troubleshooting.md](references/limitations-and-troubleshooting.md).
- For declarative YAML manifests (`service.yaml` and `express-link.yaml`), read [yaml-templates.md](references/yaml-templates.md).
