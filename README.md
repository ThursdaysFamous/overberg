# overberg.co

Personal landing page for **Adam Overberg** — civic tools and web apps built
on open government data, starting in Chicago.

Live at **[overberg.co](https://overberg.co/)**.

## What's here

Dependency-free static pages — a shared `style.css` (Modernist: Archivo, zero
radius, 2px rules, one red), an inline SVG mark (the Chicago flag star), no build
step and no framework, the same philosophy as the projects it links to. Served via
GitHub Pages (`CNAME` → `overberg.co`, `.nojekyll`).

- `index.html` — the landing page, a hub for what I'm currently building.
- `why/index.html` → **[overberg.co/why](https://overberg.co/why/)** — why
  districtry exists: the formats Illinois counties hand their boundary data
  over in, what the county-clerk correspondence returned, the same gap in
  other states, and the case for publishing the file you already have.
- `why/still-incomplete/index.html` → **[overberg.co/why/still-incomplete](https://overberg.co/why/still-incomplete/)**
  — the second edition (October 2026): why districtry is still incomplete, the
  six reasons its recorded gaps keep coming up, and what a state could publish to
  close most of them. Its numbers are a dated snapshot, typed by hand.
- `why/one-place/index.html` → **[overberg.co/why/one-place](https://overberg.co/why/one-place/)**
  — the third edition (December 2026): why every state should collect who governs
  where, at every level of government, in one place. Its numbers are a dated
  snapshot, typed by hand.

- `2026-in-review/index.html` → **[overberg.co/2026-in-review](https://overberg.co/2026-in-review/)**
  — districtry's 2026 in review (December 2026): from the Chicago map in July
  to all fifty states in November, what the map does now, who used it, and
  what comes next. Its numbers are a dated snapshot, typed by hand.

- `3.14159/index.html` → **[overberg.co/3.14159](https://overberg.co/3.14159/)**
  — a pie recipe book, linked from the π in the home page footer. Three pies on
  one all-butter crust, written in grams, with a standard/deep-dish switch,
  guided steps and timers. It's its own self-contained page (its own fonts and
  styles, not the Modernist system), with progress and notes kept in each
  visitor's browser.

What it links out to:

- **[districtry](https://districtry.com/)** (formerly the Chicago District
  Explorer) — click any point (or search an address or ZIP code) and see every
  civic district that contains it, plus who represents you there. It started
  in Chicago and now answers in a growing list of states; its front page lists
  every live place, so this site links there rather than keeping its own list.
  The Illinois map is embedded live on the page.
- **[districtry on Google Play](https://play.google.com/store/apps/details?id=com.districtry.app)**
  — the Android app, public since November 2026. The home page and the Why
  page's closing buttons link it. There is no iPhone app.

The numbers on both pages (places live, Illinois layers, Illinois counties
served, recorded gaps) are read from
[districtry.com/stats.json](https://districtry.com/stats.json) when the page
loads; the values written in the HTML are only what a reader sees without
JavaScript, so update them when you touch the page.

## Develop

No build step. Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/
```

## Deploy

Pushing to `main` publishes to [overberg.co](https://overberg.co/) via GitHub
Pages.
