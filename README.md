# NEELAN

A card-game score keeper you can install on a phone's home screen. Works offline.
Plain static files: no build step, no dependencies.

## Files
| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.webmanifest` | App name, colours and icons used when installing |
| `sw.js` | Service worker: caches everything so the app opens offline |
| `icons/` | 192/512 px icons, maskable icons for Android, Apple touch icon, favicon |
| `fonts/` | Inter font served locally so it also works offline |
| `vercel.json` | Vercel settings: static site, no build, correct headers for the service worker and manifest |

## Deploy to Vercel

**Option A – Vercel CLI**
```bash
npx vercel          # first time: log in and link the project (accept the defaults)
npx vercel --prod   # deploy to production
```

**Option B – Git import**
1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. On vercel.com → *Add New… → Project* → import the repo.
3. Framework preset: **Other**. Leave build command and output directory empty. Deploy.

Vercel gives you HTTPS automatically, which PWAs require.

## Test locally
```bash
python3 -m http.server 8080
```
Open http://localhost:8080 (service workers are allowed on localhost without HTTPS).

## Install on a phone
- **Android / Chrome:** menu ⋮ → *Install app*.
- **iPhone / Safari:** Share → *Add to Home Screen*.

## Shipping an update
After changing any file, bump `VERSION` in `sw.js` (e.g. `neelan-v1` → `neelan-v2`) and redeploy.
Users get the new version the next time they open the app online.
Scores live in the browser's localStorage and survive updates.
