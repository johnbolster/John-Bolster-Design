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
- The project detail overlay (`#proj`), with real URLs `/projects/<slug>` handled by the History API. In production each one is served from its own generated page (see the SEO pages below), so unknown slugs get `public/404.html`. `vercel.json` redirects retired slugs.

**Content sources.**
- `src/data.js` (`JB`): stats, services, and projects (slug, copy, `seoTitle`/`seoDescription`, `cover`, `images`). Project images are Cloudinary URLs. `cld()` in main.js inserts size and format transforms after `/upload/`.
- `src/seo-content.js`: `INTRO`, `SERVICES`, `PROCESS`, `INDUSTRIES`, `FAQ`. This copy is used only by the build-time pages.
- Some stats are duplicated as literal HTML in `index.html` (the `#numbers` section). When changing a stat, update both `index.html` and `data.js`.

**Build-time SEO pages (`vite.config.js`).** The `seoPages()` plugin runs after bundling and writes into `dist/`:
- A `<noscript>` crawlable summary into `index.html`, replacing the `<!--SEO-->` marker.
- `/services`, `/faq`, `/saratoga-springs-brand-designer`, and `/freelance-brand-designer` as standalone HTML pages with their own inline `<style>`.
- One page per project with its own meta tags and JSON-LD.
- `sitemap.xml`, `robots.txt`, and `llms.txt`.

## Design rules

Follow these in every session. If a request conflicts with them, say so before doing the work.

### Positioning
- This is an all-around design portfolio focused on John as a designer. Brand strategy is one service, not the focus.
- Distinkt is a main menu item and is treated differently from regular portfolio pieces (its own orange takeover stop, not a project card). Its job is to drive traffic to distinktai.com and show John's AI skills.

### Look and feel
- Light-toned overall. Keep it that way unless John says otherwise. Dark moments (`data-dark` sections, menu, wipe transition) are accents.
- The core concept is "The Line": a blue line that draws itself as you scroll, moving through 3D space. New sections and pages should work with it, not compete with it.
- Main reference site: khanhnguyen.design.

### Typography
- Headlines: Bebas Neue Pro SemiExpanded in two weights, Bold and Middle. The contrast between them is intentional. Never add other weights of it.
  - Bold (`BebasProBold`, class `.bb`): the biggest headlines, such as the hero name, About, Journey, What I do, Work and Contact, plus the Distinkt label (`.dk-mine`) and headings on the generated pages and 404 page.
  - Middle (`BebasPro`, `--display`, class `.d` without `.bb`): all other display type, such as the Journey years and email address.
- No serif display type, except the Distinkt headline (`.dk-h`), which uses DM Serif Display (`--serif`, Google Fonts) to set it apart from the rest of the site. Do not use it anywhere else.
- Body: Geist (Google Fonts), loaded in 300, 400 and 500.
- Labels: Geist Mono (Google Fonts), loaded in 400 and 500.

| Style | Font | Size | Line height | Notes |
|---|---|---|---|---|
| `body` | Geist | 16px | 1.55 | |
| `.lede` | Geist | clamp(15px, 1.15vw, 18px) | 1.6 | max-width 34ch |
| `.small` | Geist | 14px | 1.55 | color `--muted` |
| `.mono` | Geist Mono | 11px | inherit | uppercase, .14em tracking, color `--muted` |
| `.d` | Bebas Middle (Bold with `.bb`) | set per element with clamp() | .86 | uppercase, no wrap, auto-shrunk to 90% of screen width by `layout()` |

### Color
Light (default):
| Token | Hex | Use |
|---|---|---|
| `--bg` | #ECEAE2 | Page background, warm paper |
| `--ink` | #121413 | Text, menu background |
| `--muted` | #5E6360 | Labels, secondary text |
| `--hair` | #D3D0C6 | Thin rules and borders |
| `--line` | #2234E0 | The Line, focus outlines, accents |
| `--orange` | #F47920 | Distinkt takeover panel, video progress |
| `--black` | #0A0A0A | Distinkt text and button, wipe transition background |

Dark sections (`data-dark`, faded in by `TOK` in `main.js`):
| Token | Hex |
|---|---|
| bg | #0B0C0B |
| ink | #F1F1EE |
| muted | #9AA09C |
| hair | #2C2F2D |
| line | #7C8AFF |

Other colors in use:
| Hex | Use |
|---|---|
| #4B5CFF | Menu link hover |
| #9AA09C | Menu labels, wipe label |
| #DFDCD3 | Image placeholder behind About photo and project cards |
| #F4F1EA | Cream text and controls on the Distinkt video bar and button |
| #FFFFFF | Project view background |
| #E4E4E1 | Project view rules |
| #F4F4F2 | Project image placeholder |
| #EFEFEC | Project video placeholder |
| #F1F1EE | Wipe transition text |
| #FFF6C9 / #FFD84D | Lightbulb glint in Journey |

Colors should live in one place. **Not yet fixed:** they are repeated in four places, so a change must be made in all of them until this is cleaned up:
1. `:root` in `src/style.css`, plus the `#proj` overrides
2. `src/main.js`: `BLUE`/`ORANGE` (~line 321) and `TOK` (~line 425) as RGB arrays
3. The inline `<style>` in `page()` in `vite.config.js`
4. `public/404.html`

### Motion
- Motion and interactivity are a big part of the experience.
- No bouncy, bendy or elastic motion, especially on images. Keep movement smooth and controlled (eased, no overshoot).
- Always respect "reduce motion" settings with the existing flat fallback (`go3d` is false, no `.is3d` class). New sections must read well in flat mode too.

### Images
- Full-size project images (1900 to 2400px wide) are hosted on Cloudinary and listed in `src/data.js`. Use those, not local copies. Let `cld()`/`srcset()` in `main.js` handle sizing.
- Keep projects in the live site's order unless John says otherwise: Siena, King Brothers Dairy, DLG, Alliance 180, Finishline, Auryon (the `order` array in `main.js`).

### Copy
These apply to site copy and override John's workspace writing rules where they differ:
- No em dashes, ever.
- No Oxford comma, to match the existing copy.
- Keep it short and direct.

### Process
- Before any visual change, show John the result in the local preview (localhost:3000) before committing.
- Never push without asking John first.
