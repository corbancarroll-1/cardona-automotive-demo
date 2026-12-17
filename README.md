# Cardona's Automotive: demo site

Demo website concept for **Cardona's Automotive** (Cardona Automotive Services Inc; Google lists it as "Cardonas Automotive"), 40 County Road 106, Georgetown, TX 78626, (512) 863-6363. Google: 4.8 from 130 reviews. No website, checked 2026-12-17 (only old Facebook posts).

## Pain points it answers
- Rural county-road location is hard to find: a **"Find us" route** section, GPS tip about the two spellings, directions button, and a county-road-sign hero.
- No services list: six service cards (cars to lifted trucks).
- Name spelled differently on Google: schema.org lists every spelling so search ties them together.
- Open Saturdays is a selling point vs. chains: live open/closed status and hours card.

## Look
Texas county-road sign: Zilla Slab + Public Sans, highway green, caliche white, sign yellow.

## Photos
None yet (Chrome went offline before they were pulled). The road-sign art is a placeholder marked `PHOTO SLOT`; the Google Maps listing has shop photos to use.

## To confirm (marked * on the site)
- 10+ years; A/C and maintenance services; the TX-29 / CR 106 route; "Se habla español".

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Central Time. The owner edits one file: `data/hours.json` (holidays and a banner notice go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts (OFL licenses in `assets/fonts/`), headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. The form has a honeypot and client-side checks; it is demo-only and sends nothing. Wire it to a real endpoint and validate on the server before launch.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
