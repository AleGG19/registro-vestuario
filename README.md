# Registro de Vestuario (PWA)

Installable web app (static files, no build step) for the costume-making master register.
The UI lives here and is served by GitHub Pages; data and Google Calendar are handled by a
Google Apps Script web app that works as a JSON API.

- `API_URL` in `index.html` is public, but every request must carry the access code. Without it the
  API answers `auth` and returns nothing. The code is typed once per device and stored only in that
  browser's localStorage; it is never part of this repo.
- Do not commit the access code or the Apps Script `Secret.gs`.
- All paths are relative, so it works under `https://<user>.github.io/<repo>/`.

## Update

1. Edit `index.html` (or other files).
2. Bump `CACHE` in `sw.js` (e.g. `vestuario-shell-v2`) if cached files changed, so phones refresh.
3. Commit and push; Pages republishes in about a minute. Reopen the app twice to pick up the update.

If the Apps Script deployment URL changes, update `API_URL` in `index.html`.
