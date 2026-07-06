# Mumin Distributors — Website

Maryland-based, factory-direct apparel wholesale. A refined, editorial single-page
site: ivory + terracotta palette, elegant serif headlines, and a gold-ringed
monogram crest.

## Structure

| File | Purpose |
|------|---------|
| `index.html` | Full single-page site (nav, hero, categories, seal, footer) |
| `styles.css` | All styling, tokenized with CSS variables |
| `app.js` | Sticky nav, mobile menu, scroll-reveal, dynamic year |
| `logo.svg` | Primary monogram crest (ivory coin, gold ring, terracotta M) |
| `logo-seal.svg` | Circular wax-seal lockup with wrapped wordmark |

## Run locally

It's a static site — open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages).
For GitHub Pages: Settings → Pages → deploy from the `main` branch root.
