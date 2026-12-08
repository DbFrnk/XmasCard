# XmasCard

A static greeting-card editor and animation playground. The editor runs in the browser; it does not upload your images.

- `docs/index.html` is the card maker. Downloaded PNGs are still images; use “Save Editable Project” to save your editable settings, artwork, and optional wheel SVGs.
- `docs/animation_playground.html` previews motion and the dog-bark sound with an uploaded PNG or GIF.
- The dog-bark sample is in `docs/dog-bark.mp3`. Its source and CC0 1.0 license are credited in the playground.

## Create and share an encrypted card

1. Open the published card maker over HTTPS. Upload artwork and enable its animation, or select a matching circle and mask SVG pair for an interactive wheel. Drag the wheel in the preview to position it, adjust its size, and preview turns.
2. Select **Create Encrypted Card**. It downloads a self-contained HTML card and shows its secret share link.
3. Add the downloaded HTML file to `docs/cards/`, then commit and push it. The link works after GitHub Pages deploys the file.
4. Share the full link. Its key is in the URL fragment; anyone with the full link can open the card.

The card contents, including wheel artwork, are encrypted in the browser with AES-GCM before download. The HTML file contains the ciphertext, not the key. GitHub Pages does not receive the fragment key in the normal page request.

## Publish with GitHub Pages

In the repository settings, open **Pages**, select **Deploy from a branch**, choose `main` and `/docs`, then save. GitHub Pages will publish `docs/index.html` as the site homepage.
