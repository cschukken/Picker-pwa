Picker — PWA Pack

How to deploy (GitHub Pages):
1) Create a new repository (e.g., picker-pwa) on GitHub.
2) Download and unzip this pack. Drag ALL files into the repo (index.html, manifest.json, service-worker.js, icons/).
3) Commit and push.
4) In the repo: Settings → Pages → Deploy from branch → choose 'main' (or 'master') and /root. Save.
5) Wait ~1 minute. Your URL will be: https://<your-username>.github.io/<repo-name>/
6) Open that URL in Safari on iPhone. Share → Add to Home Screen.
7) After first open, it also works offline (service worker caches files).

Netlify / Vercel:
- Drag the folder to Netlify or import on Vercel. No build step needed.

Updates:
- After editing files, bump the CACHE version in service-worker.js (e.g., picker-cache-v2) so users get the new files.
