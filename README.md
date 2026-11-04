# RM Engineers — Website

Static marketing website for **RM Engineers** (Moga, Punjab) — manufacturer of precision **Shafts**, **Automobile Components**, **Hydraulic Components** and **Pneumatic Components**.

Plain HTML / CSS / JS — no build step, no framework, no backend. Deployable as-is to any static host (Vercel, GitHub Pages, Netlify, S3, etc).

## Pages

| Route | Description |
|---|---|
| `index.html` | Home — hero, trust badges, product preview, why-us, process, CTA |
| `about.html` | About Us — story, mission/vision, values, timeline, registrations |
| `products.html` | Products — detailed sections for Shafts, Automobile, Hydraulic & Pneumatic components |
| `contact.html` | Contact — address, phone numbers, business hours, embedded map (no contact form by design) |
| `404.html` | Not-found page |

## Structure

```
.
├── index.html
├── about.html
├── products.html
├── contact.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── vercel.json
└── assets/
    ├── css/style.css
    ├── js/main.js
    ├── icons/        (favicons, apple-touch-icon)
    └── images/        (product & brand imagery)
```

## Local preview

Any static file server works, e.g.:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Deploy to Vercel

This repo needs no build command or output directory — Vercel auto-detects a static site.

1. Import the GitHub repo at [vercel.com/new](https://vercel.com/new)
2. Framework preset: **Other** (static)
3. Build command: *(none)*
4. Output directory: `.`
5. Deploy

## Brand

- Colors sampled from the company letterhead: red `#d9321f`, blue `#0b5a92`, deep blue `#06263f`
- Fonts: [Sora](https://fonts.google.com/specimen/Sora) (headings) + [Manrope](https://fonts.google.com/specimen/Manrope) (body), via Google Fonts
- Logo cropped from the official RM Engineers letterhead
- Product photography sourced from Wikimedia Commons (freely licensed)

## Contact (as shown on the site)

- Shop No. 29, RM Engineers, Kania Khas, Dharamkot, Moga, Punjab, 142042
- +91 62830 06445 · +91 98789 67405
- GSTIN `03JDJPS7695A1Z4` · IEC `JDJPS7695A` · MSME `UDYAM-PB-20-0141966`
