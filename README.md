# Aki Bonsai Studio

Built and maintained by [gtkrshnaaa](https://github.com/gtkrshnaaa).

Design stock bonsai studio site with specimen catalogue, seasonal care guide, nursery visit, studio journal, and a reservation list.

The product requirements live in [docs/prd.md](docs/prd.md). The site renders directly from `file://` with no build step and ships with an unprivileged nginx container and Playwright coverage.

## Design Direction

Quiet Japanese-Scandinavian paper scroll with rice canvas, celadon washes, sumi ink, and persimmon seals. Rice paper canvas, celadon washes, sumi ink text, persimmon seals, Shippori Mincho display headings with Jost body copy, asymmetric scroll spacing, and quiet ruled details. All visual styling lives in a single bespoke `src/styles/site.css`.

## Features

- Catalog search and species filters with empty state reset.
- Eight detail pages with facts, editorial sections, favorite toggle, and related items.
- Persistent specimen reservation list drawer with quantity controls, clear, and completion feedback.
- Journal index and four full articles, plus 2 info pages.
- Eight 720px 8-bit PNG item renders authored in Three.js and screenshotted through headless Chromium.
- Accessibility: skip link, focus trap, focus restoration, live regions, and automated axe checks.
- Creator attribution in every footer and metadata block.

## Pages

| Route | Purpose |
| --- | --- |
| `index.html` | Home |
| `pages/specimens.html` | Nursery bench |
| `pages/specimens/<slug>.html` | Detail pages |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Journal articles |
| `pages/care.html` | Care Guide |
| `pages/visit.html` | Nursery Visit |

## Local Preview

Open `index.html` directly in a browser, or serve over HTTP:

```bash
python3 -m http.server 4335 --bind 127.0.0.1
```

## Container Deployment

```bash
./scripts/sh/deploy.sh
```

Published on `http://127.0.0.1:4335` by default. Override with `HOST_PORT=4435 ./scripts/sh/deploy.sh`. Other commands: `./scripts/sh/redeploy.sh` and `./scripts/sh/teardown.sh`.

## Automated Tests

```bash
npm ci --ignore-scripts --no-audit --no-fund
npx playwright install chromium
npx playwright test --config tests/playwright.config.js
```

## 3D Item Renders

```bash
npm run render:items
```

The renderer is at `scripts/tools/render-items.js` with scene builders in `scripts/tools/renderer.js`.

## Architecture

```text
w0026-aki-bonsai/
├── index.html
├── pages/
├── assets/images/items/
├── src/
│   ├── data/, state/, lib/, components/, pages/
│   ├── styles/site.css
│   └── main.js
├── scripts/sh/, scripts/tools/
├── docker/
├── tests/
├── docs/prd.md
├── tasks/
├── package.json, package-lock.json
├── LICENSE
└── README.md
```
