# Gated Skills — CI/CD Factory for Governed Claude Skills on Google Cloud

A minimal, production-oriented CI/CD template for authoring, quantitatively evaluating, security-scanning, and hot-swapping Claude Skills (`SKILL.md`) via **Claude Plugin Evals** and **Google Cloud Agent Registry (`ENABLED_BLOCKING`)**.

## Pipeline Flow

```text
Pull Request (skills/**)
  └── Stage 1: `claude plugin eval . --runs 1` (WITH vs. W/OUT ablation)
        • Uploads `report.html` + `aggregate-result.json` as GitHub Actions artifacts
        • Writes ablation score table to GitHub Step Summary
        • Blocks merge if WITH score < 1.00 or skill fails to fire

Merge to main
  └── Stage 2: Agent Registry Standalone Skills (`--location=global`, `ENABLED_BLOCKING`)
        1. Uploads candidate revision `rev-gh-<sha>-<run>` (live `defaultRevision` untouched)
        2. Polls `scanResult.scanState == SUCCEEDED`
        3. Fails pipeline & blocks promotion if any security findings are detected
        4. Promotes `--default-revision` only on 0 findings -> zero-redeploy hot-swap for live agents
```

## Included Skill (`cloud-run-ambient-express-links`)

Authored to the [`google/skills`](https://github.com/google/skills) specification, covering post-cutoff Cloud Run Ambient Networking & Express Links gotchas:
- `--ambient-networking` silently defaults to `regional`; Express Links require `--ambient-scope=global`
- Mandatory source runtime SA roles (`roles/trafficdirector.client`, `roles/cloudtrace.agent`, plus `roles/run.invoker` on destination) that fail silently at runtime if omitted
- Numeric `PROJECT_NUMBER` in `--source-services` / `--destination-services` URIs
- Plain `http://` only + existing `Authorization` header suppresses Envoy OIDC token injection
- `--matches-hostname` immutability, scope incompatibilities (Worker Pools, IAP, Agent Gateway), and `view=EXPRESS_LINK_VIEW_FULL#` status syntax

### Verified Ablation Results (`claude plugin eval`)

| Eval Case | WITH Skill | W/OUT Skill | Delta | Skill Fired |
| :--- | :---: | :---: | :---: | :---: |
| `create-express-link` | **1.00** | 0.00 | **+1.00** | Yes |
| `troubleshoot-silent-routing-failure` | **1.00** | 0.00 | **+1.00** | Yes |
| `check-incompatibilities-and-status` | **1.00** | 0.50 | **+0.50** | Yes |
| `refactor-oidc-to-express-link` | **1.00** | 0.75 | **+0.25** | Yes |
| **Mean** | **1.00** | **0.31** | **+0.69** | **4/4 (100%)** |

## Required GitHub Actions Configuration

Configure these in **Settings → Secrets and variables → Actions** (using Workload Identity Federation — no static JSON keys):

| Type | Name | Description |
| :--- | :--- | :--- |
| Secret | `GCP_WIF_PROVIDER` | Workload Identity Federation provider resource name |
| Secret | `GCP_SA_EMAIL` | CI service account (`roles/aiplatform.user` on model project + `roles/agentregistry.user` on workload project) |
| Variable | `WORKLOAD_PROJECT_ID` | GCP project hosting Agent Registry Standalone Skills |
| Variable | `MODEL_PROJECT_ID` | GCP project with Vertex AI Claude models enabled |
| Variable | `CLOUD_ML_REGION` | Vertex AI region (default: `global`) |
| Variable | `CLAUDE_MODEL` | Claude model ID for evals (default: `claude-sonnet-5-5`) |
