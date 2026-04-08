# Setup and use — GCP Cloud Run + GitHub Actions

---

## Prerequisites

| Requirement | Notes |
|-------------|--------|
| **GCP project** | Billing, **Artifact Registry**, **Cloud Run** API enabled. |
| **WIF for GitHub** | Workload Identity Pool + Provider bound to your GitHub org/repo. |
| **Deployer SA** | `CICD_SA_EMAIL` — Artifact Registry writer, Cloud Run admin (or narrower), **Service Account User** on the runtime SA. |
| **Runtime SA** | `CLOUD_RUN_RUNTIME_SA` — Cloud Run revision identity. |

---

## 1. Repository variables (shared)

Create in **Settings → Secrets and variables → Actions → Variables**:

| Variable | Purpose |
|----------|---------|
| `WIF_PROVIDER` | Full WIF provider resource name. |
| `CICD_SA_EMAIL` | Deployer service account email (auth action). |
| `GCP_PROJECT_ID` | Target project id. |
| `RESOURCE_PREFIX` | Prefix for image and Cloud Run resource names. |
| `DEPLOY_ENV` | Environment segment (`prefix-env-service`). |
| `ARTIFACT_REGION` | Artifact Registry host segment (e.g. `us`). |
| `SERVICE_REGION` | Cloud Run region. |
| `ARTIFACT_REPO` | Artifact Registry repository id. |
| `CLOUD_RUN_RUNTIME_SA` | Runtime service account email. |
| `CLOUDRUN_DEPLOY_INCLUDE_JSON` | **Required** — array of deploy rows (schema below). |

**Optional:** `VPC_NETWORK`, `VPC_SUBNET`, `CLOUD_RUN_SET_SECRETS`, and for **`build-push-deploy-workflow.yaml`** only: `CLOUDRUN_JOB_DEPLOY_INCLUDE_JSON`.

---

## 2. `CLOUDRUN_DEPLOY_INCLUDE_JSON` (main workflow matrix)

Single-line or compact JSON array; each object is one **matrix row** passed into **`cloudrun-deploy-reusable.yaml`**.

**Required keys per row:**

| Key | Type | Meaning |
|-----|------|--------|
| `service_name` | string | Short name → becomes `{prefix}-{env}-{service_name}`. |
| `path_filter` | string | Top-level directory for **paths-filter** (watches `{path_filter}/**`). |
| `application_directory` | string | Repo directory (used for `url.txt` output). |
| `docker_file_path` | string | Dockerfile path from repo root (e.g. `./ui/Dockerfile`). |
| `deploy_kind` | string | `service` or `job`. |
| `env_port` | string | Container port (e.g. `8080`). |
| `set_env_vars` | string | `KEY=val` list for `--set-env-vars` (can be empty `""`). |
| `allow_unauthenticated` | boolean | **`true`** only if this service may be invoked without IAM. |
| `execute_job_after_deploy` | boolean | For `job` only; usually **`false`** in production. |

**Example** (format as one line for the GitHub Variable UI):

```json
[
  {
    "service_name": "YOUR_FRONTEND_SERVICE",
    "path_filter": "YOUR_FRONTEND_DIR",
    "application_directory": "YOUR_FRONTEND_DIR",
    "docker_file_path": "./YOUR_FRONTEND_DIR/Dockerfile",
    "deploy_kind": "service",
    "env_port": "8080",
    "set_env_vars": "",
    "allow_unauthenticated": false,
    "execute_job_after_deploy": false
  },
  {
    "service_name": "YOUR_API_SERVICE",
    "path_filter": "YOUR_API_DIR",
    "application_directory": "YOUR_API_DIR",
    "docker_file_path": "./YOUR_API_DIR/Dockerfile",
    "deploy_kind": "service",
    "env_port": "8080",
    "set_env_vars": "",
    "allow_unauthenticated": false,
    "execute_job_after_deploy": false
  }
]
```

Adjust directory and service names to match **your** repository layout.

---

## 3. `CLOUDRUN_JOB_DEPLOY_INCLUDE_JSON` (optional job workflow)

Same schema as above; typically one row with `"deploy_kind": "job"`. Used only by **`build-push-deploy-workflow.yaml`**.

---

## 4. Workflow wiring (reusable template)

- **Reusable implementation:** `.github/workflows/cloudrun-deploy-reusable.yaml` (`on: workflow_call`).
- **Caller:** `.github/workflows/main.yml` uses  
  `uses: ./.github/workflows/cloudrun-deploy-reusable.yaml`  
  and passes one **matrix row** per include object via `with:` + `${{ matrix.* }}`.

---

## 5. First run

1. Build images locally from your Dockerfiles.
2. Set all variables, including valid JSON for **`CLOUDRUN_DEPLOY_INCLUDE_JSON`**.
3. Push to **`main`** / **`latest`** or run **workflow_dispatch** (optional **skip_deploy** / **skip_path_filter**).

---

## 6. Reuse from another repository

Reference a **pinned tag or SHA** of this repo:

```yaml
jobs:
  deploy:
    uses: <YOUR_ORG>/<YOUR_REPO>/.github/workflows/cloudrun-deploy-reusable.yaml@<TAG_OR_SHA>
    secrets: inherit
    with:
      wif_provider: ${{ vars.WIF_PROVIDER }}
      # …same `with` keys as main.yml
```

---

Return to [README](../README.md)
