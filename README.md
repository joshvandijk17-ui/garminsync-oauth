# GarminSync OAuth information site

A small, static website documenting a personal-use GarminSync/rclone integration. **Do not upload training exports, `rclone.conf`, tokens, client secrets, or other private data to this repository.**

## Publishing using GitHub Pages

1. Create a **public** repository named `garminsync-oauth` in your GitHub account.
2. Upload `index.html`, `privacy.html`, and `.nojekyll` to the repository root (the README is optional).
3. In repository **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
4. Once the site is live, use:
   - Home: `https://joshvandijk17-ui.github.io/garminsync-oauth/`
   - Privacy: `https://joshvandijk17-ui.github.io/garminsync-oauth/privacy.html`
5. In Google Auth Platform → Branding, use those two links, save, and add the authorized domain `joshvandijk17-ui.github.io` if Google accepts it. Google may require verification of the domain or reject shared hosting domains; review its error if so. Do not invent or claim ownership of any domains.
6. Return to Audience and try **Publish app**. If publishing fails, Google may impose other restrictions or verification; hosting these files alone does not guarantee approval.
7. After publication, reconnect the *existing* remote: `rclone config reconnect gdrive:`. Test with `rclone lsd gdrive:GarminSync/`.
