# Good Market — 30 High-Protein Breakfasts

Landing page for the e-book *30 High-Protein Breakfasts* (€6.99, payment via Hotmart).

The page is `index.html` plus `styles.css` (compiled Tailwind v3) and the images in `images/`. Google Fonts and the Meta Pixel load from their official CDNs.

If you add new Tailwind classes to `index.html`, rebuild the CSS:

```bash
npx tailwindcss@3 -i input.css -o styles.css --minify
```

To publish it with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
