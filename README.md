# L24 Global

Bilingual (EN/ES) portfolio site for L24 Global — strategic video production & creative positioning, Gainesville, FL.

- `index.html` — English homepage (Tailwind via CDN, vanilla JS). Source of truth for layout and English copy.
- `work/<client>/index.html` — English case study pages (e.g. `work/rmc-property-group/`).
- `i18n/*.json` — Spanish copy for each page. Keys match the `data-i18n` attributes.
- `es/…` — Spanish pages, **generated**. Don't edit by hand.
- `sitemap.xml` — **generated** (all pages, both languages, with hreflang). `robots.txt` points to it.
- `assets/l24-logo.png` — logo file used by the case study pages.

## After editing

```sh
node build-es.mjs
```

Run this after any change to an English page or Spanish JSON, then commit everything (including `es/` and `sitemap.xml`). If you add a `data-i18n` element, add its Spanish string to that page's JSON; the build stops and lists any that are missing. Links to other pages on the site get a `data-l10n-href` attribute so the Spanish version points to the Spanish page.

To add a page: create the English page, its Spanish JSON, and add it to `PAGES` in `build-es.mjs`.

## Local SEO notes

- Structured data (JSON-LD `ProfessionalService`) is in the `<head>` of `index.html`. Once the Google Business Profile is live, add its URL — plus Instagram / YouTube / Vimeo profile URLs — to `"sameAs"`.
- Keep the business name and phone (`L24 Global`, `(305) 857-2326`) identical everywhere: site, Google Business Profile, Yelp, Bing Places, Apple Business Connect, Facebook.
- Search `index.html` for `PLACEHOLDER` to find editable embeds, phone and email.
