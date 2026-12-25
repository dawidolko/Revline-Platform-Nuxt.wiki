# Revline

![Revline: a picture of the project above a band with its logo, its name and revline.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Revline-Platform-Nuxt/images/banner.jpg)

Revline gathers motoring headlines from many publishers into one feed and lets you keep only the makes you care about. Next to the news it shows official safety recalls from the EU Safety Gate and NHTSA, matched to the cars in a garage that lives only in your browser. It shows the headline, a short lead where the publisher allows it, and the link: articles are always read at the publisher.

The site is generated statically with Nuxt 4 and served by GitHub Pages. A scheduled GitHub Actions workflow refreshes JSON snapshots in `data/` and redeploys when they change. Polish is at `/`, English at `/en/`.

**Live site:** https://revline.dawidolko.pl

## Features

- One feed from Polish and international publishers, filtered by make, topic and language.
- EU Safety Gate and NHTSA recalls with hazard and remedy, in Polish and English.
- Browser-only garage (no account): EU matches are marked "possible", US matches by model and year; service reminders.
- Launch calendar of premieres found in the feeds.
- A page per make with its news and recalls.
- Every screen names its sources and the update time; stale data is labelled.
- WCAG 2.2 AA target in both themes, checked with axe; no tracking.

![Revline home page, light theme](https://raw.githubusercontent.com/dawidolko/Revline-Platform-Nuxt/main/docs/screenshots/home-light.webp)

![Garage, light](https://raw.githubusercontent.com/dawidolko/Revline-Platform-Nuxt/main/docs/screenshots/garage-light.webp)

## Data sources

Publisher RSS/Atom feeds (listed in [shared/sources.ts](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/shared/sources.ts)), EU Safety Gate weekly reports, and the NHTSA recalls flat file. None needs a key. Terms: [.docs/data-sources.md](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/.docs/data-sources.md).

![Recalls list](https://raw.githubusercontent.com/dawidolko/Revline-Platform-Nuxt/main/docs/screenshots/recalls-light.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/Revline-Platform-Nuxt/blob/main/package.json):

- Nuxt ^4.7.1 (static generation), Vue ^3.5.46, vue-router ^5.5.3, `@nuxtjs/i18n` ^10.7.0
- UnoCSS ^66.13.0 plus hand-written CSS tokens
- TypeScript ^5.9.3, vue-tsc, ESLint 10 via `@nuxt/eslint`, Prettier 3
- Data jobs: Node 24 scripts with `fast-xml-parser`
- Tests: `node:test`, Playwright with `@axe-core/playwright`

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. The data belongs to its sources. Photos are CC0 and credited in `public/credits.json`; brand names and logos belong to their owners.
