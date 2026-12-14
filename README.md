# Hunter Español — PWA

Hunter-themed rapid travel Spanish learning app (Spain / LatAm variants),
converted from a single-file build into an installable, offline-capable
Progressive Web App for static hosting. No build step, no backend, no account.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HQ radar, phrase deck + slot lab, alphabet/pronunciation, 5 scenarios, blind listening + shadowing drills, audio engine) |
| `manifest.json` | Web App Manifest (`Hunter Español` / `Hunter ES`, standalone, portrait) |
| `sw.js` | Service worker: caches the app shell, icons and Google Fonts (stale-while-revalidate), versioned caches |
| `icons/icon-192.png` | Install icon 192×192 |
| `icons/icon-512.png` | Install icon 512×512 |
| `icons/icon-maskable-512.png` | Maskable icon 512×512 (Android adaptive icons) |
| `icons/apple-touch-icon.png` | iOS home-screen icon 180×180 |

All paths are relative (`./manifest.json`, `./sw.js`, `./icons/...`), so the
app works from a subpath such as `https://USERNAME.github.io/hunter-espanol/`.

## Progress saving & backup

- Progress auto-saves to `localStorage` under the versioned key
  `hunter_es_progress_v1` (XP, streak, mastered phrases, blitz/blind best
  scores, shadowing combo, scenario clears, Nen radar stats, region/engine/
  speed/SFX/Zetsu preferences). Loaded data is deep-merged and type-sanitised
  onto full defaults, so partial or corrupt saves never break the app.
- **Backup / Restore** (header button): copy a Base64 save code or download a
  `.json` backup; restore by pasting a code or uploading the `.json`. Imports
  are validated; invalid data is rejected and nothing is overwritten.
- Clearing browser site data deletes local progress — keep a backup code
  somewhere safe before switching phones.

## Offline behaviour

After the first online visit, the UI, saved progress and the browser's
built-in Spanish `speechSynthesis` TTS work fully offline. The online
"natural voice" TTS endpoint still needs a network connection; offline the
audio engine falls back to the built-in voice. Google Fonts are cached after
first load; before that, system fonts are used.

## Deploy to GitHub Pages

Replace `USERNAME` with your GitHub username (repo name: `hunter-espanol`).
Create the (empty) repository on GitHub first, then from inside this folder:

```bash
cd hunter-espanol-pwa
git init
git add .
git commit -m "Hunter Español PWA"
git branch -M main
git remote add origin https://github.com/USERNAME/hunter-espanol.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: Deploy
from a branch → Branch: `main` / `/ (root)` → Save.**

Your app will be live at:

```
https://USERNAME.github.io/hunter-espanol/
```

Open it on your phone, then use the browser menu **Add to Home Screen /
Install app** to install it.

To publish an update later:

```bash
git add .
git commit -m "Update Hunter Español"
git push
```

> Before pushing an update that changes `index.html`, bump `CACHE_VERSION`
> in `sw.js` (e.g. `v1` → `v2`) so installed copies clear the old cache.

## Test locally

Service workers need HTTP(S) — opening `index.html` as a `file://` URL runs
the app but skips offline caching. Serve it instead:

```bash
cd hunter-espanol-pwa
python3 -m http.server 8000
# open http://localhost:8000/
```

Then check Chrome DevTools → **Application** tab: Manifest and Service
Workers should show no errors, and progress should survive a full reload.
