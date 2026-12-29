# Metis Box — metisbox.com

Static website for Metis Box: private local AI hardware and white-glove on-site deployment for Chicago & the North Shore, IL.

## Files

- `index.html` — the home page (header, hero, Why Local AI, Turnkey Systems, How It Works, contact footer)
- `styles.css` — all styling, including self-hosted `@font-face` rules
- `favicon.svg` — site icon
- `fonts/` — self-hosted Instrument Serif and Inter (woff2, SIL Open Font License); no third-party font requests

No build step, no dependencies, no JavaScript.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy on Cloudflare Pages

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git (or Direct Upload).
2. Select this repository.
3. Build settings: Framework preset **None**; Build command **leave empty**; Build output directory **/** (root).
4. Deploy, then add the custom domains `metisbox.com` and `www.metisbox.com` under the project's Custom domains.

All calls to action are `mailto:db@metisbox.com` links.

## Editing

Contact email, pricing, and copy live directly in `index.html`. Colors and type scale are CSS custom properties at the top of `styles.css`.

The service-area pages are under /chicago-north-shore/ and the articles are under /articles/. When changing contact details or pricing, update every page and its JSON-LD, then update lastmod in sitemap.xml.
