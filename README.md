# HIT STROI SHYMKENT

Static furniture catalogue for Shymkent. Design "Skyline" — the palette is taken only from the logo colours (black #030406, night navy #050B14, steel #0C426E, brand blue #0C72C2, sky #7ED2FF, white #F9F9F8, graphite, silver). Three themes: **Night** (default), **Ocean**, **Day**. The site supports Kazakh and Russian, product galleries, and WhatsApp inquiries with each product's name, price, and photo link.

## Hosting

This folder is the final website. Upload `index.html`, `assets/`, `data/`, `favicon.ico`, `robots.txt`, `llms.txt`, and `_headers` to the hosting provider's web root. For GitHub Pages, publish this repository and select branch `main` with folder `/ (root)` in **Settings → Pages**.

For a local preview, open PowerShell in this folder and run:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080/`.

## Page structure

Hero with animated "skyline" (three towers of real project photos) → Catalogue (5 category rows) → Hits (generated from `data/catalog.js`) → Order steps → About → Reviews (TikTok) → Cities (Shymkent, Turkestan, Taraz) → FAQ → Contacts.

## Main files

- `index.html` — page structure, metadata and structured data (schema.org: FurnitureStore, OfferCatalog, HowTo, FAQPage).
- `assets/css/site.css` — design system: logo colour tokens, three themes as CSS variables, responsive styles.
- `assets/js/site.js` — catalog, galleries and language switching (original code, unchanged), plus a separate redesign layer at the end: theme switcher, extra translations (`data-x`), category counts/prices, hits carousel and product ItemList JSON-LD.
- `data/catalog.js` — product details, prices, and image paths.
- `assets/images/` — optimized, used site images.
- `llms.txt` — plain-language summary of the business and full model list for AI assistants (ChatGPT, Claude, Perplexity, Gemini).
- `robots.txt` — allows search engines and AI crawlers.

`assets/video/hero-room-sweep.mp4` is no longer used.

When prices or models change in `data/catalog.js`, also update the price ranges in `index.html` (JSON-LD + FAQ), the FAQ text in `assets/js/site.js`, and `llms.txt`. Counts, "from" prices and hits update automatically.
