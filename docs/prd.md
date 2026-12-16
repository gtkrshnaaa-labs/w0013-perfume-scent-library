# Product Requirements Document: Maison Sillage Perfume House

- Repository: `w0013-perfume-scent-library`
- Concept: Perfume house scent library
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Luxe dark plum and champagne gold symmetric editorial

## 1. Product Summary
Maison Sillage is a design stock perfume house site with a fragrance library, scent guide, atelier visit page, and a discovery sample tray.

## 2. Goals
- Present fragrances with clear families and note pyramids.
- Teach visitors how to read and wear a fragrance.
- Support a discovery sample tray and private visit requests.
- Deliver a luxurious, original symmetric editorial design.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Fragrance enthusiasts, gift buyers, and visitors looking for an unhurried, appointment-led perfume atelier.

## 5. Brand and Visual Direction
Dark plum nearly black canvas, champagne gold rules and accents, Italiana display headings with Josefin Sans body copy, centered symmetry, and thin-line architectural frames. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/fragrances.html` | Scent library catalog with search, filters, and samples |
| `pages/fragrances/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/notes.html` | Notes Guide |
| `pages/atelier.html` | Atelier |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Family, Concentration, Top notes, Base), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent discovery tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `perfume-scent-library` for favorites and discovery tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.MaisonSillageApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-perfume-scent-library/VERIFICATION.md`.
