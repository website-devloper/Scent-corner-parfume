# Scent Corner — Parfumerie de Niche (Maroc)

A luxury perfume e-commerce website (static HTML/CSS/JS) for **Scent Corner**, a Moroccan niche & designer fragrance boutique.

## Features
- Dark luxury theme (black + gold), bold Montserrat typography
- Home, Shop (41 products, live brand/category filtering + pagination), Product details, Cart, Checkout, Wishlist, Categories, About, FAQ, Contact, Blog, account & legal pages
- Working cart / wishlist / quick-view (localStorage), prices in Moroccan Dirham (DH)
- **Bilingual:** French (default) + Arabic with full **RTL** support — language switcher in the top bar (`assets/js/i18n.js`)
- Real brands: Amouage, Xerjoff, Parfums de Marly, Orto Parisi, Mancera, Nishane, Casamorati, Essential Parfums, Thomas Kosmala, Nasomatto, Fragrance du Bois

## Run locally
Open `index.html` in a browser, or serve it:
```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## Deploy
Static site — no build step. Deploy the folder as-is to any static host (Vercel, Netlify, GitHub Pages).

## Structure
- `index.html` + page `*.html` — the pages
- `assets/css/style.css` — styles (theme + RTL at the end of the file)
- `assets/js/main.js` — cart/wishlist/quick-view/slider logic
- `assets/js/i18n.js` — French/Arabic switcher + RTL
- `assets/img/perfume/` — product & banner imagery
- `assets/video/` — hero video

---
Built on the "Jewlfy" HTML template, fully re-themed for perfumery.
