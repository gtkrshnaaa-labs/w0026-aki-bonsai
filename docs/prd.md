# Product Requirements Document: Aki Bonsai Studio

- Repository: `w0026-aki-bonsai`
- Concept: Bonsai nursery and ceramic pot studio
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Quiet Japanese-Scandinavian paper scroll with rice canvas, celadon washes, sumi ink, and persimmon seals

## 1. Product Summary
Aki Bonsai Studio is a design stock bonsai nursery site with a specimen catalogue, care guide, nursery visit details, studio journal, and reservation list.

## 2. Goals
- Present specimens with species, age, height, and pot.
- Explain seasonal bonsai care plainly.
- Support a reservation list, favourites, and quick look.
- Create a calm, highly original visual world around slow horticulture.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Plant lovers, collectors, and design-conscious visitors looking for thoughtful bonsai and pottery.

## 5. Brand and Visual Direction
Rice paper canvas, celadon washes, sumi ink text, persimmon seals, Shippori Mincho display headings with Jost body copy, asymmetric scroll spacing, and quiet ruled details. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/specimens.html` | Nursery bench catalog with search, filters, and reserve |
| `pages/specimens/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/care.html` | Care Guide |
| `pages/visit.html` | Nursery Visit |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Species, Age, Height, Pot), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent specimen reservation list drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `aki-bonsai` for favorites and specimen reservation list state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.AkiBonsaiApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-aki-bonsai/VERIFICATION.md`.
