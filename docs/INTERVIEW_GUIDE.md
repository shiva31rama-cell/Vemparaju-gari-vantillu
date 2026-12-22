# Vemparajugari Vantillu — Project and Interview Guide

## 1. Explain it simply

This is a bilingual digital menu for one brand with two product areas: restaurant food and traditional pickles. A visitor opens the site, chooses Restaurant or Pickles, browses categories, searches in English or Telugu, and opens an item to view its configured price/size details.

Interview introduction:

> “I built a mobile-first digital menu for a restaurant and pickle business using React and Vite. The menu is stored separately from the UI, so restaurant items and pickle items can be maintained as data. The application supports English, Telugu and bilingual display, remembers the language choice locally, and includes responsive layouts and PWA/offline app-shell behavior. Business contact and address details are left pending until the owner confirms them.”

## 2. Technologies

| Technology | Responsibility |
| --- | --- |
| React | Components and interactive pages |
| JavaScript | Menu display, filtering, UI state and browser interactions |
| Vite | Development server and production build |
| CSS | Responsive interface and visual styling |
| Browser local storage | Persists selected language preference |
| Web App Manifest | PWA install metadata |
| Service Worker | Caches the app shell and same-origin assets after a successful visit |
| GitHub Actions | Build validation |
| Sitemap and robots file | Search-engine crawl guidance |

## 3. Customer workflow

1. The visitor opens the website from its URL or QR destination.
2. A brief brand splash is shown; the intro clip is optional and the UI falls back if it is unavailable.
3. The home screen offers Restaurant Food and Pickles.
4. The selected area loads its category data from `src/data/menu.js`.
5. The visitor chooses the language mode: Telugu, English or both.
6. Search filters menu records by English and Telugu item names.
7. Selecting an item opens a detail sheet with the configured price/serving options.
8. Language preference is saved in local storage.
9. On repeat visits, the service worker can serve cached app-shell assets when the network is temporarily unavailable.

## 4. Code structure

- `src/App.jsx`: main page composition, splash, category navigation, search, item detail, and contact/location views.
- `src/data/menu.js`: canonical restaurant/pickle categories and menu records.
- `src/main.jsx`: React startup and service-worker registration.
- `src/styles.css`, `src/clip.css`: design and layout styles.
- `public/assets/`: approved brand/food/pickle assets.
- `public/manifest.webmanifest`: install metadata.
- `public/sw.js`: offline app-shell caching.
- `vite.config.js`: build/development configuration.
- `.github/workflows/build.yml`: build verification.

Keep item names and prices in the data file rather than hardcoding duplicates inside components.

## 5. Run locally

```bash
npm install
npm run dev
```

Build and preview:

```bash
npm run build
npm run preview
```

## 6. Interview questions

**Why separate menu data from the component?**  
It lets the business content change without rewriting the page logic and keeps the source of truth in one place.

**How does multilingual support work?**  
Each menu item stores English and Telugu labels. The selected display mode determines which label or combination is rendered.

**What is local storage used for?**  
It stores a small preference, such as selected language, in the visitor's browser. It is not a server database or account system.

**What does the service worker cache?**  
The app shell and same-origin static files after a successful load. It cannot guarantee that first-time visits work offline or that every external service is available.

**Does this application place orders?**  
No. It is a browsing/catalogue experience. It does not submit an order, process a payment or confirm inventory.

**Why are contact and address details pending?**  
Public business information must be verified by the owner. Publishing guessed details can misdirect customers.

## 7. Business-data checks before launch

Confirm all menu names, Telugu spellings, prices, serving sizes, availability, ingredients/allergens, approved photos, phone number, ordering workflow, map link and opening hours with the business owner. The current contact and location views remain placeholders until those details are verified.

## 8. Suggested interview walkthrough

1. Open the splash and home screen.
2. Switch between Restaurant and Pickles.
3. Toggle Telugu, English and bilingual display.
4. Search an item and open its details.
5. Show the menu data file and explain how a price change flows to the UI.
6. Explain PWA metadata and service-worker cache behavior.
7. State clearly that the site is a static catalogue, not an online ordering backend.
