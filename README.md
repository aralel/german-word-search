# Website — German Word Search

```sh
cd website && python3 -m http.server 8000   # then open http://localhost:8000
```

## Screenshots

The images in `images/` are web-sized exports of the raw App Store captures in
`ios/store-assets/raw/` (see `ios/README.md`, "App Store screenshots & creative assets").
After re-capturing, re-export them as WebP (660 px wide for iPhone, 1200 px for iPad).

The captioned screenshots in `images/screenshots/` come from `ios/store-assets/screenshots/<device>/en/`,
exported as WebP at 360 and 720 px wide (iPhone) and 600 and 1200 px wide (iPad).

## Editing notes

- After changing `styles.css`, bump the `?v=` value in all four HTML files.
- When the App Store listing goes live, replace the two TestFlight links in `index.html` with `images/badges/app-store.svg`, and the
  `testflight.apple.com` selector in its last script.
- The article counts in "Der, die or das?" come from `ios/GermanWordSearch/Resources/WordThemes.json`
  (unique nouns). Recount them when the word lists change.
- Update `lastmod` in `sitemap.xml` when a page changes.
