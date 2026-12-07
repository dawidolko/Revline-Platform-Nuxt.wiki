# FAQ

### How often does the data update?

News every hour (`cron: '17 * * * *'`). Recalls only on the 05 UTC and 17 UTC runs, so twice a day. A redeploy happens only when a snapshot actually changed.

### Why does `npm run fetch:news` fail with a syntax error?

The jobs are TypeScript files run directly with `node` (`node scripts/fetch/news.ts`). That needs Node 24 (`.nvmrc`). Run `nvm use` first.

### What happens when a feed or source is down?

A failing feed keeps its previous items and `news.ts` fails only if every feed fails. If a source changes shape, `npm test` (which includes `check:data`) fails and nothing is committed.

### Why are EU recall matches only "possible"?

Safety Gate alerts name models in free text and give production dates instead of model years, so an EU match can only be "possible"; confirm it with the VIN at a dealer. NHTSA lists every model and model year a campaign covers, so a US recall either matches or not (`shared/match.ts`).

### Is NHTSA text translated into Polish?

No. NHTSA publishes in English only; the text is shown as published and marked `lang="en"` under Polish labels. Safety Gate text is downloaded in both English and Polish. Nothing is machine translated.

### Where is my garage stored?

In your browser only (`localStorage`). There is no account or server.

### The browser tests cannot connect.

They need a built site on port 3000: `npm run build`, then `npm run preview`, then `TEST_BASE_URL=http://localhost:3000 npm run test:e2e`. Install Chromium with `npx playwright install chromium`.

### The README calls the US source the "NHTSA Recalls API". Is that right?

The job (`scripts/fetch/nhtsa.ts`) downloads NHTSA's daily recalls flat file (`FLAT_RCL_POST_2010.zip`) with `If-Modified-Since`, not a per-vehicle API.
