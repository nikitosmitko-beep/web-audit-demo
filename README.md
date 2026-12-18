# web-audit: evidence-based website audit (demo)

A URL goes in, a PDF report comes out. Every finding comes with a measurement, a DOM element or a screenshot, and is re-checked on an independent second page load before it reaches the report.

> This repository shows what the tool does and what it produces. The source code is in a private repository and can be shown on a call or shared on request.

![Report summary](screenshots/report-summary.png)

## What it does
- Opens 4 key templates (home, collection, product, contact) on **desktop and mobile** with Playwright and a real Chrome.
- Runs **Lighthouse** (performance, lab data) and **axe-core** (accessibility), plus 33 of its own rules: viewport / zoom settings, horizontal scroll, overlays (pop-ups, cookie banners) covering the first screen, add-to-cart below the fold on mobile, small tap targets, broken internal links, missing H1 / meta description / product schema, unlabelled form fields, size-guide issues, console errors, Core Web Vitals (LCP, CLS, TBT)…
- **Re-verifies** each finding on a second load and marks it *reproduced* or *unconfirmed*; the summary shows the reproduced share.
- Ranks fixes P1–P3 by severity, position in the purchase journey and effort (S/M/L).
- Renders a branded **HTML + PDF** report (white-label `--brand` option) with evidence screenshots.
- Safe by design: GET-only, respects `robots.txt`, link checks are capped, no form submissions, no logins, and no conversion or revenue forecasts.

## Sample output
[`sample-report-fictional-store.pdf`](sample-report-fictional-store.pdf) is a full report on a **fictional** local demo store (not a real business): 19 findings, 6 of them P1, 100 % reproduced on a second load, 87 s run.

![Evidence example](screenshots/evidence-example.jpg)

## Quality
- 12 automated tests, including an end-to-end run against a local fixture store.
- Built with AI-assisted development (Claude Code); every rule was verified against real pages and the fixture before use.

**Stack:** Node.js · Playwright · Lighthouse · axe-core · Chrome headless PDF
