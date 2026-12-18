# Cloud Run Ambient Networking & Express Links — Limitations & Troubleshooting

## Hard Incompatibilities (Do NOT Recommend Express Links For)

| Unsupported Target / Feature | Why |
| :--- | :--- |
| **Cloud Run Jobs, Worker Pools, or Instances** | Only **Cloud Run Services** are supported as source or destination. |
| **Cross-project or cross-region calls** | Source and destination services must be in the **same project and same region**. |
| **`--ambient-scope=regional`** | Express Links require **`global`** scope; regional scope silently fails to route. |
| **Agent Gateway on Cloud Run / SWP on same source service** | Agent Gateway requires `regional` scope; Express Links require `global` scope. |
| **Source service with Agent Identity + mTLS-bound tokens** | Not supported on the source service of an Express Link. |
| **Destination secured by Identity-Aware Proxy (IAP)** | Express Links cannot forward traffic to IAP-protected destination services. |
| **Cloud Run Sandbox container traffic** | Traffic originating inside Cloud Run sandbox containers is not supported. |
| **First-generation execution environment** | Ambient Networking requires second-generation execution environment. |
| **UDP or inbound end-to-end HTTP/2** | Ambient Networking only supports HTTP and TCP; inbound e2e HTTP/2 unsupported. |
| **Multiple destinations per Express Link** | Each Express Link supports exactly **one** destination service (up to 5,000 Express Links per project). |

## Troubleshooting Playbook

### Symptom: Express Link created cleanly, but requests time out or fail to reach destination
1. **Check `--ambient-scope` on source service:**
   ```bash
   gcloud beta run services describe SOURCE_SERVICE --region=REGION --format=yaml | grep ambient
   ```
   If `run.googleapis.com/ambient-scope` is `regional` or missing, update with `--ambient-networking --ambient-scope=global`.
2. **Check source service account IAM roles:**
   Verify `roles/trafficdirector.client` AND `roles/cloudtrace.agent` are granted on the project. Missing roles do **not** block Cloud Run deployment, causing silent sidecar failures.
3. **Wait up to 2 minutes** after `express-links create` for routing config propagation to running source instances.
4. **Check scheme:** Ensure the calling app uses `http://` (not `https://`) when targeting `--matches-hostname` or the deterministic URL.
5. **Check `--matches-hostname` replacement:** If `--matches-hostname` is set, calling the deterministic URL no longer matches — you MUST call `http://<matches-hostname>`.

### Symptom: `403 Forbidden` from destination service
1. **Non-deterministic URL used:** Ensure you are calling the **deterministic URL** (or `--matches-hostname`), never the legacy non-deterministic URL.
2. **Existing `Authorization` header:** Check that your application code does NOT send an `Authorization` header (which suppresses sidecar OIDC token injection).
3. **Missing invoker binding:** Verify `roles/run.invoker` is granted to the source service's runtime service account on the destination service.
4. **Default `run.app` URL disabled:** Confirm the destination service still has its default `run.app` URL enabled.

### Symptom: `Cloud Run Service name is too long` during creation
- When the destination service name + project number exceeds 63 characters, it has no deterministic URL. Pass `--matches-hostname="logical-name"` explicitly.

### Symptom: Missing/stale source info in `EXPRESS_LINK_VIEW_FULL`
- Known Preview behavior: `gcloud beta network-services express-links describe 'NAME?view=EXPRESS_LINK_VIEW_FULL#' --location=global` returns destination info cleanly, while source revision / negotiated auth fields may appear missing or stale without affecting actual traffic routing.
