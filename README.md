# Kalori SA (كالوري السعودية) — bilingual launch landing page

Static, standalone landing page for the Kalori SA Arabic-first iPhone calorie and macro tracker.
Live: https://kalorisa.app/ (Arabic, default) and https://kalorisa.app/en/ (English).

- Arabic (RTL) by default, with an English toggle (top of page). The choice is remembered in the browser.
- Primary call to action: Download on the App Store (`https://apps.apple.com/sa/app/kalori-sa/id6850306738`).
- No build step. Cairo is self-hosted in `fonts/`.

## Files
- `index.html` — Arabic launch page.
- `en/index.html` — English launch page.
- `CNAME` — custom domain `kalorisa.app`.
- `.nojekyll` — tells GitHub Pages to serve files as-is.
- `privacy/`, `terms/`, `support/` — legal and support pages used by the App Store listing.

## Waitlist backend
The previous waitlist form is unlinked from the public pages. The Cloudflare Worker endpoints stay in place so existing signup data is preserved:

- `POST /api/waitlist`
- `POST /api/engagement`

Anonymous engagement tracking, Meta Pixel, and TikTok Pixel remain on both landing pages.

## Local preview

    python3 -m http.server 8000
    # open http://localhost:8000
    # Arabic preview: set localStorage kalorisa_lang=ar, or open with an Arabic browser language

## Deploy
Push to the `main` branch. GitHub Pages serves the site root, Cloudflare proxies `kalorisa.app`, and the `kalorisa-waitlist-api` Worker continues to handle `/api/*` plus page-load logging.
