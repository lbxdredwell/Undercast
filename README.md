# Undercast

A phone-installable web app (PWA). On first launch it asks for your US ZIP code, saves it on the device, and shows an hourly forecast: temperature, rain chance, rainfall, sunrise/sunset.

- ZIP -> coordinates: [Zippopotam.us](https://zippopotam.us/) (free, no key)
- Forecast: [Open-Meteo](https://open-meteo.com/) (free for non-commercial use, no key)
- Saved in `localStorage`: your ZIP, units, the ZIP's coordinates, and the last forecast, so it opens instantly and works offline with the last forecast.

## Host it on GitHub Pages

1. Create a new public repo (e.g. `undercast`).
2. Upload everything in this folder to the repo root (`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`).
3. Repo **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/undercast/`.

## Install it on your phone

- **iPhone (Safari):** open the URL, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the URL, tap the ⋮ menu, then **Install app** (or **Add to Home screen**).

Use the ⚙ button to change the ZIP code, switch between °F/inches and °C/mm, or pick the look: **Terminal** (default, matches the Linux `rain` script) or **Modern** (cards and icons).

## Updating

Edit the files in the repo. If you change `index.html`, bump `CACHE` in `sw.js` (e.g. `undercast-v4`) so installed copies pick it up.
