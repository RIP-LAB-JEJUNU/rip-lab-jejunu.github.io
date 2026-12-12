# RIP Lab @ JejuNU — Official Website

Rare & Invisible Physics Laboratory (RIP Lab), Department of Physics, Jeju National University.

Live site: https://rip-lab-jejunu.github.io/

## Structure
- `index.html` — the entire site (single static page; Tailwind via CDN, no build step)
- `images/` — member photos, experiment images, social-share thumbnail (`og-image.png`)
- `sitemap.xml`, `robots.txt`, `google9bcac740758ccd7d.html` — search-engine files (do not remove or rename)

## Deployment
GitHub Pages serves the root of the `main` branch; pushing to `main` publishes the site.

## Local preview
`python3 -m http.server 8000`, then open http://localhost:8000/
