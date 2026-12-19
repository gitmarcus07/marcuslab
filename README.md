# MarcusLab

Portfolio site for Marcus Scout — live at https://marcuslab.in

## About this repository

Recovered on 19 Dec 2026. The original Next.js source lived in the
`gitmarcusb07/marcuslab` repository, which became inaccessible, and no local
copy existed. This repo is a faithful recovery of the live production site:

- `index.html` + `_next/`, `images/`, `audio/`, `icon.png`,
  `manifest.webmanifest`, `robots.txt`, `sitemap.xml` — the exact built site
  served by marcuslab.in, mirrored asset-for-asset. It runs as a plain static
  site: serve this folder with any static host (Vercel, Netlify, GitHub Pages)
  and it works as-is, animations and audio included.
- `privacy-policy/` and `terms-and-conditions/` — CleanSnap legal pages
  (also served at marcuslab.in/privacy-policy/ and
  marcuslab.in/terms-and-conditions/ via rewrites; deliberately not linked
  from the main site).
- `original-source-fragments/` — the surviving pieces of the original
  Next.js source: `package.json` (Next 16, React 19, three.js, framer-motion,
  GSAP, Tailwind 4), `next.config.ts`, and the social-icons components.
  Useful as the starting point if the site is ever rebuilt from source.

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000 (or the port `serve` prints).

## Deploy

Import this repo into Vercel as a static site (no build command, output
directory = root), or drag the folder into any static host.
