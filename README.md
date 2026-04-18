# Nandish — Personal Portfolio

Minimal, cinematic personal website. One file. Zero build step.

---

## Stack

- Vanilla HTML / CSS / JS
- GSAP 3 + ScrollTrigger (CDN)
- Lenis smooth scroll (CDN)
- Inter font (Google Fonts CDN)

---

## Deploy in 30 seconds

### Option 1 — Netlify (recommended, free)
1. Go to [netlify.com](https://netlify.com) → **Add new site → Deploy manually**
2. Drag and drop the `index.html` file into the drop zone
3. Done. Your site is live at a `*.netlify.app` URL.
4. To use a custom domain: **Site settings → Domain management → Add custom domain**

### Option 2 — Vercel (free)
1. Go to [vercel.com](https://vercel.com) → **Add New → Project**
2. Upload or link a GitHub repo containing `index.html`
3. Vercel auto-detects it as a static site — just click **Deploy**

### Option 3 — GitHub Pages (free)
1. Create a new GitHub repository (e.g. `nandish-portfolio`)
2. Upload `index.html` to the root of the repo
3. Go to **Settings → Pages → Branch: main → / (root)** → Save
4. Live at `https://yourusername.github.io/nandish-portfolio`

### Option 4 — Custom domain + any static host
Just upload `index.html` to any web host (Hostinger, Cloudflare Pages, etc.)
Point your domain's DNS to the host. No build step needed.

---

## Customisation

| What                  | Where in index.html                            |
|-----------------------|------------------------------------------------|
| Name / title          | `<title>`, `.hero-name-text`, `.nav-logo`      |
| Hero subtitle words   | `.hero-sub-word` spans                         |
| About text            | `.about-line` spans                            |
| Skill cards           | `.skill-card` blocks (name, desc, icon)        |
| GitHub link           | `href` on the GitHub `.contact-link`           |
| Email address         | `href="mailto:..."` + visible text span        |
| Footer year           | `© 2025 Nandish` in `<footer>`                 |
| Animation speed       | `duration` values in the JS `gsap.timeline()`  |
| Accent colour         | Add a CSS variable in `:root` and reference it |

---

## Performance notes

- All animation libraries load from fast CDNs (Cloudflare + jsDelivr)
- GSAP `will-change` is set only on animated elements
- Lenis uses native `requestAnimationFrame` — no layout thrash
- No images, no heavy assets — page is < 20 KB HTML + ~120 KB JS (CDN cached)

---

© 2025 Nandish
