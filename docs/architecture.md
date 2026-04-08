# Architecture

```mermaid
flowchart LR
  subgraph gh [GitHub Actions]
    C[main.yml caller]
    R[cloudrun-deploy-reusable.yaml]
    C -->|uses workflow_call| R
  end
  subgraph gcp [Google Cloud]
    AR[Artifact Registry]
    CR[Cloud Run]
    R --> AR --> CR
  end
```

The **caller** only defines **when** to run and **which JSON** expands into matrix rows. The **reusable** workflow performs checkout, path detection, OIDC auth, image build/push, and `gcloud` deploy.

---

Return to [README](../README.md)
