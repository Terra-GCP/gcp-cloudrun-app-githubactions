# Containers

This repo is structured as a **small monorepo** with separate images for:

- **`client/`** — web UI (see `client/Dockerfile`).
- **`server/`** — API (see `server/Dockerfile`).
- **`placeholder/`** — optional assets / auxiliary build examples.

**Which images deploy** — and under **what Cloud Run names** — is defined entirely by **`CLOUDRUN_DEPLOY_INCLUDE_JSON`** (see [docs/setup-and-use.md](docs/setup-and-use.md)), not by fixed workflow strings.