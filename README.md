# Diet Thali

Personal, unlisted PWA. A single-page, offline-capable diet chart — vegetarian, soy-free, egg-free, food-only. No build step, no dependencies.

## Structure

- `index.html` — the entire app (markup, styles, meal data, rendering logic).
- `manifest.webmanifest` — PWA manifest, scoped to `/diet/`.
- `service-worker.js` — cache-first service worker for offline use (`diet-thali-v13`).
- `icons/` — app icons (192, 512 and Apple touch sizes).
- `robots.txt` — blocks indexing (`noindex`); the page is also unlisted (no links from the profile site).

## Deploy

Static hosting only. Intended for GitHub Pages as a project site at `okpranavbansal.github.io/diet/`:

```bash
git remote add origin git@github.com:okpranavbansal/diet.git
git push -u origin main
```

Then enable Pages in repo Settings → Pages → Deploy from branch `main` / root.

## Updating the chart

Edit the `days` object inside the `<script>` block in `index.html`. Recalculate calorie/protein targets every 4–6 weeks as body composition changes (see the "Nutrition Targets" card for the current two-gear targets).
