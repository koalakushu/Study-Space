# Study Space PWA

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload **all six files** in this folder to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon.svg`
   - `icon-192.png`
   - `icon-512.png`
3. In repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`.
4. Open the HTTPS GitHub Pages URL.

## Install
- iPhone: open the published site in Safari → Share → Add to Home Screen.
- Android: open the published site in Chrome → menu (⋮) → Install app / Add to Home screen.

## Offline behavior
After the first successful visit while online, the service worker caches the app shell so the main planner can open offline. Planner data is stored in the browser's localStorage. It is not synced between devices, so use the Backup button to export a copy.

## Notes
- PWA installation requires HTTPS (GitHub Pages provides HTTPS).
- The browser may take a short time to activate the service worker; reload once after the first visit.
- Updating `sw.js`'s CACHE_NAME when making major releases forces a fresh cache.
- This package does not add a school-calendar database or PDF text extraction.
