# AllergenOps — Official Marketing Site

Standalone static landing page for **AllergenOps**, completely separated from the core React application (`AllegenOrps`) so there is zero routing overlap.

## Routes
- `/` — Main landing page (*The Inspection Plate* identity + interactive 14-category synthetic demo)
- `/features` — Structured V1 capability matrix & scope boundaries (G2 / Capterra ready)
- `/pricing` — Dedicated pricing page (`USD 49` one-time single-site licence, pre-launch notice, buyer FAQ, copyable enquiry brief)
- `/guide` — Local-first operator guide

## Deploy to Vercel
1. Open Vercel → **Add New Project** → Import `HakimDev-tech/allergenops-site`.
2. Leave Framework Preset as **Other** (pure static HTML/CSS/JS, zero build step required).
3. Deploy — Vercel automatically serves clean URLs (`/`, `/features`, `/pricing`, `/guide`) with security headers from `vercel.json`.

## G2 & Capterra Marketplace URLs
Once deployed at `https://allergenops-site.vercel.app` (or your assigned `*.vercel.app` subdomain):
- **Website:** `https://allergenops-site.vercel.app/`
- **Features page:** `https://allergenops-site.vercel.app/features`
- **Product or pricing page URL:** `https://allergenops-site.vercel.app/pricing`

## Configuration
- Set your verified business contact email in `CONTACT_EMAIL` inside `site.js` to enable the direct `mailto:` button.
- Update the canonical URL inside `index.html`, `features/index.html`, `pricing/index.html`, `guide/index.html`, `sitemap.xml`, and `robots.txt` if you assign a different Vercel subdomain or custom domain.
