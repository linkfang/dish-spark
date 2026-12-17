# DishSpark — Official Website

The official marketing and support website for **DishSpark (食遇)** — *A Place to Treasure Every Dish, a Spark to Bring It Back.*

It is published with GitHub Pages and serves three surfaces for the App Store listing:

| Purpose | URL |
| --- | --- |
| Marketing URL (home) | https://linkfang.github.io/dish-spark-support/ |
| Support URL | https://linkfang.github.io/dish-spark-support/support/ |
| Privacy Policy URL | https://linkfang.github.io/dish-spark-support/privacy/ |

Support contact: **zero2anything@outlook.com**

## Highlights

- **Bilingual** — English and 简体中文, switchable from the nav; the choice is remembered in `localStorage`.
- **Magnetic dish cards** — scattered watercolor dish cards on a single shared `requestAnimationFrame` spring engine: they lean toward the pointer inside a threshold radius and spring back when it leaves.
- **Interactive picker demo** — a CSS waterfall wall that shuffles and reveals a winning dish card with sparkles, *Pick again* and *Decide*.
- **Phone stack & screen gallery** — stack and fan-deck carousels using the real App Store preview screenshots, with swipe, keyboard and autoplay (paused off-screen / on hover / with reduced motion).
- **Privacy-first by design** — no account, no third-party analytics, no tracking SDKs in the app; backups are user-created and user-placed.

## Tech stack

- [Svelte 5](https://svelte.dev) + [Vite 8](https://vite.dev) — multi-page static build, no runtime UI or animation libraries.
- Hand-written CSS design tokens (warm paper background, orange→red gradient accent, glass pills, pastel bento cards).
- Self-hosted Plus Jakarta Sans (bundled through Vite); all imagery is pre-optimized WebP/PNG/JPG in `public/`.

## Project layout

```
index.html              Home page entry
support/index.html      Support page entry
privacy/index.html      Privacy Policy page entry
public/                 Static assets (media, previews, dishes, favicon, og cover, 404, robots, sitemap)
src/
  app.css               Design tokens + shared shells / buttons / reveal / reduced-motion rules
  main-*.js             Page entry points
  lib/
    content.js          All EN/ZH copy + dish data
    i18n.js             Language store + toggle
    asset.js            BASE_URL-aware asset/page URL helpers
    boot.js             Per-page metadata + background texture bootstrap
    actions.js          reveal (IntersectionObserver) + tilt actions
    magnetic.js         Shared magnetic / spring engine
    components/         Nav, Footer, Hero, PickerDemo, Features, PrivacyBand, GalleryDeck, Faq, SupportCta, Support, Privacy, MagneticCard, PhoneStack, Sparkle
scripts/prep_assets.py  One-off asset optimization script (source files live outside this folder)
```

## Development

```bash
npm install
npm run dev        # local dev server
npm run build      # production build → dist/ (base: /dish-spark-support/)
npm run preview    # preview the production build
```

The production `base` is `/dish-spark-support/` (GitHub Pages project site). To test the build at the domain root instead:

```powershell
$env:BASE_PATH='/'; npm run build
```

## Deployment

`dist/` contains the full static site (including `.nojekyll`, `404.html`, `robots.txt` and `sitemap.xml`). Publish its contents to the `main` branch root of `linkfang/dish-spark-support`; GitHub Pages serves from `main` / `/`.

## Privacy notes

The current app version has no account system. All dishes, notes and settings live on the user's device; backups are exported manually and saved wherever the user chooses (device, in-app, or a cloud drive of their choice). No third-party analytics, advertising or tracking SDKs are enabled. See the Privacy Policy page for the full text.