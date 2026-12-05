# Undercast

A phone-installable web app (PWA) that shows the same forecast as the Linux `rain` script. On first launch it asks for your US ZIP code and saves it on the device. After that it shows today's remaining hours: temperature, rain chance, and a rain gauge per hour, plus sunrise/sunset and the day's high, low, total rain and max chance.

- ZIP -> coordinates: [Zippopotam.us](https://zippopotam.us/) (free, no key)
- Forecast: [Open-Meteo](https://open-meteo.com/) (free for non-commercial use, no key)
- Saved in `localStorage`: your ZIP, the ZIP's coordinates, and the last forecast, so it opens instantly and works offline with the last forecast.

Units are °F and inches. Each ▮ in the gauge is 0.02 in of rain, and a full bar is 0.40 in or more. Use the ⚙ button to change the ZIP.

## Host it on GitHub Pages

1. Create a new public repo (e.g. `undercast`).
2. Upload everything in this folder to the repo root (`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`).
3. Repo **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/undercast/`.

## Install it on your phone

- **iPhone (Safari):** open the URL, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the URL, tap the ⋮ menu, then **Install app** (or **Add to Home screen**).

## Updating

Edit the files in the repo. If you change `index.html`, bump `CACHE` in `sw.js` (e.g. `undercast-v5`) so installed copies pick it up.
