# The Good Life Lab — Field Manual 2026

Static class website. No build step, accounts, API keys, or external libraries are required. All content is in `index.html`, design in `style.css`, interactions in `script.js`, and original artwork and PDF in `assets/`.

## Publish on GitHub Pages
1. Create a new repository (for example `good-life-lab`).
2. Upload the contents of this folder directly to the repository root: `index.html`, `style.css`, `script.js`, `.nojekyll`, and the entire `assets/` directory. The repository root should contain `index.html`, not a nested `good-life-lab` directory. The README is optional.
3. Commit changes to `main`.
4. Open **Settings → Pages**, select **Deploy from a branch**, then `main` and `/ (root)`, and save.
5. The published URL will appear in Settings → Pages. Example: `https://YOUR-USERNAME.github.io/good-life-lab/`.

## Source and verification notes
- All artwork, chapter content, and contributor credits come from the supplied 2026 Field Manual PDF. The relationship decision tree was recreated interactively, and the original word scramble is playable. The original six-page PDF is also included.
- Six QR codes were decoded directly from the PDF. The site links to those exact URLs; external hosting availability, redirects, and destination content were not independently verified. Two links use QR redirect services; the site labels them as original resources rather than guessing their ultimate destinations.
- The original class credits are reproduced from the PDF. Confirm permission to publish the class artifact and contributor names before publishing the repository or website publicly.
- The optional reflection field is not saved or sent anywhere by the website. No analytics are included. External game websites have their own privacy policies.
- To edit a chapter, open `index.html`; to adjust the palette or spacing, edit `style.css`; to change interactive activities, edit `script.js`.
