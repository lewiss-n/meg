# Meg Beryl — portfolio website

A single-page, animated portfolio built from Meg Beryl's portfolio deck.

## Run it
Open `index.html` in a browser. For the smoothest result serve the folder locally, for example:

    python3 -m http.server 8000

then visit http://localhost:8000. Everything is self-contained (no internet needed).

## Folder
- `index.html` — the whole site: markup, styles and scripts
- `img/` — portrait photos and work samples extracted from the PDF
- `fonts/` — Playfair Display (headings, numbers) and Open Sans (text), self-hosted, SIL Open Font License
- `vendor/` — GSAP 3.12.5 and ScrollTrigger, which drive the scroll animations

## Deploy
Upload the folder as-is to any static host (Netlify, Vercel, GitHub Pages, cPanel).
