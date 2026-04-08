# GCP Cloud Run — monorepo + enterprise GitHub Actions

**Repository:** `gcp-cloudrun-app-githubactions`

Reference layout: **two deployable units** (default tree uses **`client/`** and **`server/`** directories). **All deployment identifiers** (service names, paths, env vars, auth flags) come from **GitHub Variables** — especially **`CLOUDRUN_DEPLOY_INCLUDE_JSON`** — not from hard-coded workflow values.

**Reusable implementation:** [`.github/workflows/cloudrun-deploy-reusable.yaml`](.github/workflows/cloudrun-deploy-reusable.yaml) (`workflow_call`).  
**Caller:** [`.github/workflows/main.yml`](.github/workflows/main.yml) uses  
`uses: ./.github/workflows/cloudrun-deploy-reusable.yaml`  
and passes each matrix row via `with: ${{ matrix.* }}`.

---

### End-to-end automation

```mermaid
flowchart TB
  classDef meta fill:#F1F3F4,stroke:#5F6368,stroke-width:1px
  classDef gate fill:#FEF7E0,stroke:#E37400,stroke-width:2px
  classDef gcp fill:#E8F0FE,stroke:#1967D2,stroke-width:2px

  T["Trigger · push main/latest · or workflow_dispatch"]
  J["Matrix rows · fromJSON vars.CLOUDRUN_DEPLOY_INCLUDE_JSON"]
  R["uses: cloudrun-deploy-reusable.yaml"]
  F["paths-filter + WIF auth + docker push"]
  D["gcloud run deploy · service or job"]
  T --> J --> R
  R --> F --> D

  class T,J meta
  class F gate
  class D gcp
```

---

## Pillars

| Topic | Detail |
|--------|--------|
| **No static deploy IDs** | Service names, dirs, Dockerfile paths, env strings, and `allow_unauthenticated` come from **`CLOUDRUN_DEPLOY_INCLUDE_JSON`**. |
| **Template call** | Thin caller + **one** reusable workflow (same pattern as other enterprise repos). |
| **WIF-first** | `google-github-actions/auth@v2`; no long‑lived JSON keys in workflows. |
| **Path efficiency** | Push triggers the workflow for any path; each row’s **paths-filter** skips unchanged apps. |

---

## Layout

| Path | Role |
|------|------|
| `.github/workflows/cloudrun-deploy-reusable.yaml` | Reusable build → push → deploy. |
| `.github/workflows/main.yml` | Calls reusable; matrix from **`CLOUDRUN_DEPLOY_INCLUDE_JSON`**. |
| `.github/workflows/build-push-deploy-workflow.yaml` | Optional **job** example (`CLOUDRUN_JOB_DEPLOY_INCLUDE_JSON`). |
| `docs/` | Setup, pipeline, architecture. |

---

## Documentation

| Doc | Contents |
|-----|----------|
| [docs/setup-and-use.md](docs/setup-and-use.md) | **Variables**, JSON schema, reusable wiring. |
| [docs/pipeline.md](docs/pipeline.md) | Inputs, hardening, naming. |
| [docs/architecture.md](docs/architecture.md) | Context diagram. |
| [containers.md](containers.md) | Image layout note. |

---

## Scope

CI/CD reference only. **VPC, org policy, org-level IAM**, and **production SRE** are owned by your platform team.