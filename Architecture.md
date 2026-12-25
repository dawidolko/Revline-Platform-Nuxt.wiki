# Architecture

Static generation from committed snapshots. Nuxt prerenders every page, and server routes in `server/api` are prerendered into JSON files, so the browser never calls a third-party source.

## Folder structure

```text
Revline-Platform-Nuxt/
├── .docs/            architecture, data sources, roadmap, TODO
├── .github/workflows deploy.yml, refresh-data.yml
├── .tools/scripts/   check-secrets, add-redirects, add-csp, stamp-sw, optimize-images, build-logos, screenshots
├── data/             news.json, recalls-eu.json, recalls-us.json
├── lang/             pl.json, en.json
├── public/           icons, manifest, fonts, photos, logo sprite, credits.json, a11y panel
├── scripts/
│   ├── fetch/        news.ts, safety-gate.ts, nhtsa.ts
│   ├── lib/          polite HTTP, file and text helpers
│   └── check-data.ts snapshot schema check
├── server/
│   ├── api/          home, news, recalls, makes, make/, calendar, sources, ticker (prerendered JSON)
│   └── routes/       sitemap.xml
├── shared/           types, taxonomy, matching, sources list, safe-url guard, JSON-LD
├── src/              pages, components, composables (useGarage, useSnapshot, ...), layouts
└── tests/            unit tests and Playwright specs
```

`nuxt.config.ts` sets `srcDir: 'src/'` and `@nuxtjs/i18n` with `prefix_except_default` (Polish default, English under `/en/`). Pages: home, `news`, `recalls`, `makes`, `makes/[make]`, `calendar`, `garage`, `sources`, `accessibility`, `support`.

## Data flow

```mermaid
flowchart LR
  F[Publisher RSS/Atom feeds] --> N[scripts/fetch/news.ts]
  E[EU Safety Gate weekly XML, EN + PL] --> S[scripts/fetch/safety-gate.ts]
  U[NHTSA FLAT_RCL_POST_2010.zip] --> H[scripts/fetch/nhtsa.ts]
  N --> D[(data/*.json)]
  S --> D
  H --> D
  D --> C[npm test: unit + check:data]
  C -->|commit to main| W[refresh-data.yml]
  W -->|workflow_call| B[deploy.yml: nuxt generate]
  D --> B
  B --> P[GitHub Pages]
  P --> G[Browser garage in localStorage]
```

![BMW page](https://raw.githubusercontent.com/dawidolko/Revline-Platform-Nuxt/main/docs/screenshots/make-light.webp)

## Job details

- **news.ts** reads each feed in turn with a pause, keeps headline, link, date and (only where allowed) a lead of at most 200 characters, tags makes and topics, and keeps items for 14 days. It fails only when every feed fails.
- **safety-gate.ts** downloads only weekly reports it has not seen (the first run goes back two years) and keeps the "Motor vehicles" category, in English and Polish.
- **nhtsa.ts** fetches the daily flat file with `If-Modified-Since`, so the 15 MB archive is downloaded only when it changed; it keeps vehicle campaigns from the last two years for the makes in `shared/taxonomy.ts`.

Links from data pass one `safeHref()` guard (https only; EU recalls only on `ec.europa.eu`). More: [.docs/architecture.md](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/.docs/architecture.md).
