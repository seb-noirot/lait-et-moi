# Lait & Moi

A private, offline-first breastfeeding and pumping journal PWA.

## Principles

- Session and profile data stay in the browser's local storage. The app has no backend, account, analytics, or third-party runtime requests.
- The service worker caches the app shell so the journal remains usable offline after the first load.
- Pumped volume is stored in millilitres and displayed in millilitres or US fluid ounces. Breastfeeding records track time per side; they do not estimate milk transfer.
- French, English, and Norwegian UI strings are included.
- JSON export/import provides a portable local backup.

## Run locally

Serve this directory over HTTP (service workers do not run from `file://`):

```sh
python3 -m http.server 8000
```

On Vercel, this is a static site with no build step and no environment variables.
