# Changelog

## 2026-12-12 (landing page redesign)
- Brand name is now "Ace German" in the header, page titles, FAQ and search metadata. "German Word Search" stays as
  the alternate name, and in the legal and support texts.
- Rebuilt `index.html` around downloading the app: navy hero in the store-artwork colors, store links in the
  hero and the closing section, and a "Get the app" button in the sticky header. On phones and tablets,
  the "Get the app" buttons open the matching store directly.
- iPhone and iPad visitors are sent to the open TestFlight beta, because the App Store listing
  (`id6813417610`) returned 404 in every country checked. Switch back once it is live.
- Official store badges (Google Play, Galaxy Store, Amazon Appstore) in `images/badges/`; `app-store.svg` is there
  for when the iOS app is live. All store links open in a new tab.
- TestFlight link is now a badge with the Apple logo (`images/badges/apple-logo.svg`), next to the store badges.
  All four badges have the same size and form a 2×2 grid on phones.
- Six captioned App Store screenshots and the captioned iPad one, in `images/screenshots/` (two sizes each).
- Real app icon as favicon, touch icon and header logo; QR code next to the closing store links on wide screens.
- SEO: new title, description and H1; canonical URLs on all pages; absolute Open Graph URLs;
  `MobileApplication` structured data; `robots.txt` and `sitemap.xml`.
- New content: article rules counted from the app's 3,619 unique nouns, twelve themes with sample words, FAQ.
- Corrected the theme count from "20+" to the twelve in the app.
- The stylesheet URL is versioned (`styles.css?v=20261212e`) so returning visitors don't get the old one.

## 2026-12-12
- Added Galaxy Store and Amazon Appstore download links next to the App Store and Google Play ones,
  in both the hero and the closing section. The "Get it on Android" button is now labelled "Google Play".
- The closing note now mentions Samsung Galaxy and Amazon Fire.

## 2026-12-09
- Screenshots section now uses the new App Store captures (English, iPhone 6.9" and iPad 13"):
  article quiz, game in progress, level picker, theme picker, plus a "Made for iPad too" panel.
  Images are WebP (`images/iphone-*.webp`, `images/ipad-game.webp`), about 300 KB in total instead of the old 1.7 MB of PNGs.
- Removed the outdated `images/grid.png`, `images/levels.png` and `images/themes.png`.
- Added `og:image` / Twitter card using `images/og-image.jpg` (1200×630, cropped from the App Store universal asset).
- Screenshot grid: 4 columns on desktop, 2 on narrow screens; images are no longer cropped.
