# Jobs in Puranpur

Puranpur 262122 aur Pilibhit ki naukriyan. Installable web app (PWA).

App created by Rajbir Singh Gill.

- `jobs.json` holds the job list and is updated every morning.
- `index.html`, `manifest.webmanifest`, `sw.js` and the icons make up the app.

## Making a change
Every time `index.html` changes, raise the number in both `version.json` and `APP_VERSION` in `index.html` (keep them equal). Installed apps check this and reload by themselves.
