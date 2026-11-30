# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

John Bolster's portfolio site (johnbolster.design). A single-page "camera on a line" experience: plain HTML, CSS and vanilla JavaScript (ES5 style, no framework), bundled by Vite and hosted on Vercel. Pushing to `main` on GitHub deploys to production automatically.

The owner is a designer who is new to code. Explain changes in plain language.

## Commands

```bash
npm install
npm run dev       # local preview on http://localhost:3000 (port is pinned in package.json)
npm run build     # production build into dist/, also generates the SEO pages (see below)
npm run preview   # serve dist/ locally
```

There are no tests or linters. Verify changes in the browser at localhost:3000. Run `npm run build` to check anything touching `vite.config.js`, `src/data.js` or `src/seo-content.js`, since those feed the generated pages.

## Architecture

**The 3D scroll engine (`src/main.js`).** Every `<section class="st">` in `index.html` is a stop along a z-axis. Every `.el` inside it is a fixed-position element projected from 3D. Their placement comes from data attributes, documented in a comment at the top of `<main>` in `index.html`:
- On sections: `data-gap` (distance from the previous stop), `data-hold` (how long the camera rests), `data-ease`, `data-a`/`data-ma` (where the blue line passes, desktop/mobile), `data-dark`, `data-dk` (Distinkt takeover), `data-end`.
- On elements: `data-p`/`data-mp` (screen position as fractions from center, desktop/mobile), `data-z` (depth offset), `data-f` (fly-in origin), `data-r` (rotation), `data-abs`.

`layout()` reads these attributes. It builds the camera keyframes (scroll pixels mapped to camera z), sizes `#spacer` to create scroll height, and samples the Catmull-Rom path of the blue line drawn on `#cv`. `frame()` runs every animation frame and redraws only when something moved. Mobile is `innerWidth < 760`.

**Two render modes.** `go3d` (main.js ~line 212) is false under `prefers-reduced-motion` or when canvas isn't supported. In that case the page stays a flat, readable document, styled by the "flat" block in `style.css`. In 3D mode, main.js adds `.is3d` to `<html>` and the "3D mode" CSS takes over. Changes to layout or content should work in both modes.

**Generated content.** Not everything on the page is in `index.html`. main.js builds these from `src/data.js` at runtime:
- The "What I do" service objects and star field, injected into `.svc-st`.
- The project work stops, which replace the `#work-stops` placeholder. Project order is the hardcoded `order` slug array in main.js. Per-card layout comes from the `WL` array, which has 6 entries. The "Six projects" and "0N / 06" labels are hardcoded. Adding or removing a project means updating `data.js`, `order`, `WL`, and those labels.
- The project detail overlay (`#proj`), with real URLs `/projects/<slug>` handled by the History API. `vercel.json` rewrites those URLs to `index.html` and redirects retired slugs.

**Content sources.**
- `src/data.js` (`JB`): stats, services, and projects (slug, copy, `seoTitle`/`seoDescription`, `cover`, `images`). Project images are Cloudinary URLs. `cld()` in main.js inserts size and format transforms after `/upload/`.
- `src/seo-content.js`: `INTRO`, `SERVICES`, `PROCESS`, `INDUSTRIES`, `FAQ`. This copy is used only by the build-time pages.
- Some stats are duplicated as literal HTML in `index.html` (the `#numbers` section). When changing a stat, update both `index.html` and `data.js`.

**Build-time SEO pages (`vite.config.js`).** The `seoPages()` plugin runs after bundling and writes into `dist/`:
- A `<noscript>` crawlable summary into `index.html`, replacing the `<!--SEO-->` marker.
- `/services`, `/faq`, `/saratoga-springs-brand-designer`, and `/freelance-brand-designer` as standalone HTML pages with their own inline `<style>`.
- One page per project with its own meta tags and JSON-LD.
- `sitemap.xml`, `robots.txt`, and `llms.txt`.

## Design tokens are duplicated

Colors are defined as CSS variables in `:root` at the top of `src/style.css` (`--bg`, `--ink`, `--muted`, `--hair`, `--line` blue, `--orange`, `--black`). The same values are repeated in two other places:
- As RGB arrays in `src/main.js`: `BLUE`/`ORANGE` (~line 321) and `TOK` (~line 425), which holds the light/dark pairs for the `data-dark` section fades.
- In the inline styles inside `vite.config.js` `page()`, and in `public/404.html`.

A color change needs all of these updated.

Fonts: Bebas Neue Pro SemiExpanded is self-hosted in `public/fonts/` and loaded via `@font-face` in `style.css` and `vite.config.js`. Geist, Geist Mono and DM Serif Display load from Google Fonts in the `index.html` `<head>`. Type classes: `.d` (display), `.bb` (bold Bebas), `.mono` (labels), `.lede`.
