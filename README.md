# Xuyang Chen — Personal Portfolio

A single-page, dependency-free portfolio site built from my resume.
Pure HTML / CSS / JS — no build step, no framework.

## Files
- `index.html` — page content & structure
- `styles.css` — styling (light/dark theme, responsive)
- `script.js` — theme toggle, scroll-reveal, sticky nav

## Run locally
Just open `index.html` in a browser, or serve it:

```bash
cd personal_page
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)
1. Push this folder to a repo (e.g. `xuyang-chen.github.io` for a user site,
   or any repo with Pages enabled).
2. Settings → Pages → deploy from `main` (root or `/personal_page`).
3. Done — it's static, so any host works (Netlify, Vercel, Cloudflare Pages).

## Customize
- Colors / theme: CSS variables at the top of `styles.css` (`:root` and `[data-theme="dark"]`).
- Content: edit the sections in `index.html` (About, Experience, Projects, Research, Publications, Skills, Contact).
- Stats numbers: the `.stats` block in `index.html`.
