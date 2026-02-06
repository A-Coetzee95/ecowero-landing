# EcoWero Landing Scaffold

Minimal static landing page ready for Cloudflare Pages. No build tooling required.

## Structure
- `index.html` — single-page layout with hero, What we do, Why EcoWero, and Contact sections.
- `globals.css` — helper styles and placeholder tokens; link is in `index.html`.
- `images/backgrounds/` — empty folder reserved for future assets.
- `images/mockups/hero-mockup.png` — add your hero mockup asset here (file not included).

## Local preview
Serve the folder with any static server (for example with Python):
```sh
python3 -m http.server 8787
```
Open http://localhost:8787.

## Deploying to Cloudflare Pages
1. Create a new Pages project and point it to this repository.
2. Set **Framework preset** to **None** (no build command).
3. Set **Build output directory** to `/` (root).
4. Deploy. Cloudflare will serve `index.html` as the entry point.

## Customization tips
- Replace placeholder copy in `index.html`.
- Swap design tokens in `globals.css` with your real values (see comments at top).
- Add images into `images/backgrounds/` and reference them from CSS or HTML as needed.
