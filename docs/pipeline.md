# Pipeline — Cloud Run

---

## Reusable template call

| Component | Path |
|-----------|------|
| **Reusable workflow** (`workflow_call`) | `.github/workflows/cloudrun-deploy-reusable.yaml` |
| **Typical caller** | `.github/workflows/main.yml` → `uses: ./.github/workflows/cloudrun-deploy-reusable.yaml` |
| **Job example caller** | `.github/workflows/build-push-deploy-workflow.yaml` → same `uses:` |

Callers pass **identity and tuning** via `vars.*` and **one matrix row per deployable** via `fromJSON(vars.*_INCLUDE_JSON)` → `${{ matrix.* }}` into `with:`.

---

## Variables (summary)

- **Shared GCP / WIF:** `WIF_PROVIDER`, `CICD_SA_EMAIL`, `GCP_PROJECT_ID`, `RESOURCE_PREFIX`, `DEPLOY_ENV`, `ARTIFACT_REGION`, `SERVICE_REGION`, `ARTIFACT_REPO`, `CLOUD_RUN_RUNTIME_SA`.
- **Matrix JSON:** `CLOUDRUN_DEPLOY_INCLUDE_JSON` (required for `main.yml`), `CLOUDRUN_JOB_DEPLOY_INCLUDE_JSON` (for the job example workflow).
- **Optional:** `VPC_NETWORK`, `VPC_SUBNET`, `CLOUD_RUN_SET_SECRETS`.

Full schema: [setup-and-use.md](setup-and-use.md).

---

## Hardening

- Pin third-party actions (prefer commit SHA in high-assurance environments).
- Use **GitHub Environments** + required reviewers for production.
- Restrict WIF **attribute conditions** to expected repositories and refs.

---

Return to [README](../README.md)
