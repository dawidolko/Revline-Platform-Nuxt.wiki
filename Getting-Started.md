# Getting Started

## Prerequisites

- Node.js 24 or newer (`engines.node` `>=24.0.0`, `.nvmrc` = `24`). The data jobs are `.ts` files run directly with `node`, which relies on Node 24.
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/Revline-Platform-Nuxt.git
cd Revline-Platform-Nuxt
nvm use
npm ci          # postinstall runs nuxt prepare
```

## Run and build

```bash
npm run dev       # nuxt dev, http://localhost:3000
npm run build     # nuxt generate, then add-redirects, add-csp, stamp-sw on .output/public
npm run preview   # serve .output/public on port 3000
```

## Data

```bash
npm run fetch:all    # news, then EU Safety Gate, then NHTSA
npm run fetch:news
npm run fetch:eu
npm run fetch:us
npm run check:data   # schema check of data/*.json
```

## Quality checks

```bash
npm run check:secrets
npm run typecheck     # nuxt typecheck + tsc -p tsconfig.scripts.json
npm run lint          # eslint .
npm run lint:fix
npm run format        # prettier --write .
npm run format:check
npm test              # test:unit (node --test tests/unit/*.test.ts) + check:data
npm run verify        # check:secrets, typecheck, lint, format:check, test, build, test:seo
```

## Browser tests

They run against a built and served site:

```bash
npm run build
npm run preview &                              # serves .output/public on :3000
npx playwright install chromium
TEST_BASE_URL=http://localhost:3000 npm run test:e2e
```

`test:e2e` runs `test:crawl`, `test:inner`, `test:menu`, `test:theme`, `test:overflow` and `test:a11y`. `test:seo` is separate.

## Other scripts

`npm run screenshots`, `npm run brand:assets`.
