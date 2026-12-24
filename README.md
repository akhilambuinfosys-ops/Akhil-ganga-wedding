# Akhil & Gangalekshmy — Wedding Invitation

Static bilingual (Malayalam / English) wedding invitation configured for **GitHub Pages** at `https://akhilambuinfosys-ops.github.io/`.

## Files
- `index.html` — Root side selector linking to `bride/` and `groom/`
- `og-image.jpg` — Root WhatsApp preview thumbnail (`1080 x 1080` square baseline JPEG)
- `bride/index.html` + `bride/og-image.jpg` — Bride's side invitation (`1080 x 1080` square baseline JPEG)
- `groom/index.html` + `groom/og-image.jpg` — Groom's side invitation (`1080 x 1080` square baseline JPEG)
- `.nojekyll` — Tells GitHub Pages to serve files directly without Jekyll processing

## Quick Deploy
1. Upload the contents of this folder (`index.html`, `og-image.jpg`, `bride/`, `groom/`, `README.md`, and optionally `.nojekyll`) to the `main` branch of your **Public** repository named `akhilambuinfosys-ops.github.io` (replacing the previous files).
2. In **Settings -> Pages -> Build and deployment -> Deploy from a branch**, confirm `main` and `/ (root)` are selected and saved.
3. Live links (once **Actions** finishes deploying):
   - Root: `https://akhilambuinfosys-ops.github.io/`
   - Bride's side: `https://akhilambuinfosys-ops.github.io/bride/`
   - Groom's side: `https://akhilambuinfosys-ops.github.io/groom/`

## Troubleshooting WhatsApp Thumbnail
- Open `https://akhilambuinfosys-ops.github.io/og-image.jpg` directly in a browser tab to confirm it loads with no 404.
- Test with a fresh query parameter in WhatsApp (for example, `?v=7`) so it fetches the updated preview instead of a cached empty one.

## Editing Later
- **Music start/end time:** Edit `musicStart` (currently `"4:36"`) and `musicEnd` inside `CONFIG` in `bride/index.html` and `groom/index.html`.
- **Departure times / WhatsApp RSVP numbers:** Edit `CONFIG` inside `bride/index.html` and `groom/index.html`.
