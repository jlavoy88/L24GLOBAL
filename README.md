# L24 Global

Bilingual (EN/ES) portfolio site for L24 Global — strategic video production & creative positioning, Gainesville, FL.

- `index.html` — the English page (Tailwind via CDN, vanilla JS, logo embedded). Source of truth for layout and English copy.
- `i18n/es.json` — Spanish copy. Keys match the `data-i18n` attributes in `index.html`.
- `es/index.html` — the Spanish page, **generated**. Don't edit it by hand.
- `robots.txt`, `sitemap.xml` — for search engines (sitemap lists both languages with hreflang).

## After editing

```sh
node build-es.mjs
```

Run this after any change to `index.html` or `i18n/es.json`, then commit everything including `es/index.html`. If you add a new `data-i18n` element, add its Spanish string to `i18n/es.json` too; the build stops and lists any that are missing.

## Local SEO notes

- Structured data (JSON-LD `ProfessionalService`) is in the `<head>` of `index.html`. Once the Google Business Profile is live, add its URL — plus Instagram / YouTube / Vimeo profile URLs — to `"sameAs"`.
- Keep the business name and phone (`L24 Global`, `(305) 857-2326`) identical everywhere: site, Google Business Profile, Yelp, Bing Places, Apple Business Connect, Facebook.
- Search `index.html` for `PLACEHOLDER` to find editable embeds, phone and email.
