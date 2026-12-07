# Deployment

Hosted on GitHub Pages at https://revline.dawidolko.pl. The root `CNAME` is copied into `.output/public` by a Nitro build hook in `nuxt.config.ts`.

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main`
- `workflow_dispatch`
- `workflow_call` (called by `refresh-data.yml`, because a push made with `GITHUB_TOKEN` does not start other workflows)

**Job `verify`** (Node 24, 15 min): `npm ci`, `check:secrets`, `npm audit --audit-level=high`, `typecheck`, `lint`, `format:check`, `npm test`, `npm run build`; checks `.output/public/CNAME`, `index.html` and `en/index.html`, adds `.nojekyll`; installs Chromium, serves `.output/public` on port 3000 and runs `npm run test:e2e` with `TEST_BASE_URL=http://localhost:3000`; uploads the Pages artifact.

**Job `deploy`**: `actions/deploy-pages@v4`. Concurrency group `pages`.

## Workflow: `refresh-data.yml`

File: [.github/workflows/refresh-data.yml](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/.github/workflows/refresh-data.yml)

**Triggers**

- `schedule`: `cron: '17 * * * *'` (every hour at minute 17, UTC)
- `workflow_dispatch`

**Job `refresh`** (Node 24, 20 min, concurrency group `refresh-data`)

| Step | Command | Source | When |
| --- | --- | --- | --- |
| Fetch news | `npm run fetch:news` | Publisher RSS/Atom feeds from `shared/sources.ts` | every run |
| Fetch recalls | `npm run fetch:eu` and `npm run fetch:us` | EU Safety Gate weekly report XML (`ec.europa.eu/safety-gate-alerts`), NHTSA flat file `static.nhtsa.gov/odi/ffdd/rcl/FLAT_RCL_POST_2010.zip` | only when the UTC hour is `05` or `17`, or on a manual run |
| Validate | `npm test` | unit tests + `check:data` | every run |

If `data/` changed, it commits `chore(data): refresh snapshots [skip ci]`, rebases and pushes. The `[skip ci]` marker stops the push from starting `deploy.yml` a second time.

**Job `deploy`** runs only when the snapshots changed, by calling `./.github/workflows/deploy.yml` as a reusable workflow.

## Environment variables

`.env.example` lists none: no source needs a key.

| Name | Purpose |
| --- | --- |
| `TEST_BASE_URL` | Base URL for the Playwright specs and screenshots (default `http://localhost:3000`) |
| `GITHUB_SHA` | Set by Actions; versions the service worker in `stamp-sw.mjs` |

No repository secrets are used.
