# Akhil & Gangalekshmy — Wedding Invitation

Static bilingual (Malayalam / English) wedding invitation ready for **GitHub Pages**.

## Files
- `index.html` — Root side selector linking to `bride/` and `groom/`
- `og-image.jpg` — Root WhatsApp preview thumbnail (`1200 x 630` couple-photo card)
- `bride/index.html` + `bride/og-image.jpg` — Bride's side invitation (`1200 x 630` thumbnail)
- `groom/index.html` + `groom/og-image.jpg` — Groom's side invitation (`1024 x 1024` square thumbnail)
- `.nojekyll` — Tells GitHub Pages to serve files directly without Jekyll processing

## Quick Setup
1. Replace `https://YOUR-USERNAME.github.io/REPO-NAME` in `index.html`, `bride/index.html`, and `groom/index.html` with your live GitHub Pages URL (no trailing slash).
   - If your repo is named `<username>.github.io`, use `https://<username>.github.io` instead.
2. Upload the contents of this folder to a **Public** GitHub repository on the `main` branch.
3. Go to **Settings -> Pages -> Build and deployment -> Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Live links:
   - `https://<username>.github.io/<repo>/`
   - `https://<username>.github.io/<repo>/bride/`
   - `https://<username>.github.io/<repo>/groom/`

## Editing Later
- **Music start/end time:** Edit `musicStart` (currently `"4:36"`) and `musicEnd` inside `CONFIG` in `bride/index.html` and `groom/index.html`.
- **Departure times / WhatsApp RSVP numbers:** Edit `CONFIG` inside `bride/index.html` and `groom/index.html`.
- **WhatsApp preview cache:** Add `?v=4` to the end of a link when testing updated thumbnails.
