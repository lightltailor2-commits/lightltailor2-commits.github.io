# ROSE APP STUDIO — First prototype

## Run locally
Open `index.html` in a modern browser. For PWA/offline installation, serve the folder over HTTPS or localhost (service workers require a secure context).

Example:
- Python: `python -m http.server 8000`
- Open `http://localhost:8000`

## Deploy
Upload the contents of this folder to any static hosting provider that supports HTTPS (for example GitHub Pages, Netlify, or Cloudflare Pages). Keep the files in the same folder structure.

## Included
- Responsive dashboard
- Starter app builder with live preview
- Save/open/delete projects using browser localStorage
- Export starter app as standalone HTML
- On-screen custom keyboard inside the website
- PWA manifest, service worker and SVG icon

## Limits of this first version
This is a front-end prototype, not a universal no-code app factory. Projects are saved only in the current browser/device. The custom keyboard works inside this website only; a system-wide Android keyboard needs a separate native Android IME app, and iOS keyboard extensions need a separate native iOS project. Native app builds, accounts/cloud sync, database/backend, and app-store publishing are not included.
