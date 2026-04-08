# Web client (Lit)

This client uses [Lit](https://lit.dev/) and [open-wc](https://open-wc.org/) scaffolding.

## Technologies

- **Framework:** [Lit](https://lit.dev/)
- **Scaffolding:** [open-wc](https://open-wc.org/)
- **Bundler:** [Rollup](https://rollupjs.org/)
- **Hosting:** optional Firebase deploy (see `Dockerfile` / deploy scripts)

## Requirements

Node and npm as in `package.json`, and a running API — see [server README](../server/README.md).

## Local development

Set `API_URL` to your API base URL, then:

```
npm install
npm run start
```

Build for production:

```
npm run build
```
