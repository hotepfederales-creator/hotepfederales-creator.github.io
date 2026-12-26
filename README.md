# Hotep Intelligence — Sovereign AI Ecosystem (GitHub Pages)

Static landing page for the Hotep Intelligence ecosystem, styled in Kemetic Obsidian Purple (`#14071D` / `#4A0E4E`) and Sovereign Gold (`#D4AF37`).

Site URL: **https://hotepfederales-creator.github.io/**

## Deployment (GitHub Pages)

1. Push this repository to `https://github.com/hotepfederales-creator/hotepfederales-creator.github.io` (the root user-site repo — `404.html` uses root-relative `/favicon.svg`, `/styles.css`, and `/index.html` asset paths for the user site).
   - If deploying to a project subpath (`https://<user>.github.io/<repo>/`), update the leading `/` asset/home paths in `404.html` to include `/<repo>/` so custom 404 pages resolve assets under the project prefix.
2. GitHub Pages serves `index.html` from the repo root automatically. The `.nojekyll` file ensures raw assets (e.g. `favicon.svg`) are served without Jekyll processing.
3. Wait ~1–2 minutes, then verify:
   - `https://hotepfederales-creator.github.io/`
   - `https://hotepfederales-creator.github.io/favicon.svg`
   - `https://hotepfederales-creator.github.io/404.html` (custom 404 — GitHub Pages picks up `404.html` automatically)
   - `https://hotepfederales-creator.github.io/robots.txt` and `/sitemap.xml`
4. Updates go live on every push to the publishing branch.

## Files

| File          | Purpose                          |
| ------------- | -------------------------------- |
| `index.html`  | Landing page                     |
| `styles.css`  | Theme stylesheet                 |
| `favicon.svg` | Gold Ankh in an obsidian pyramid |
| `404.html`    | Themed not-found page            |
| `robots.txt`  | Crawler rules + sitemap pointer  |
| `sitemap.xml` | SEO sitemap                      |
| `.nojekyll`   | Disables Jekyll processing       |
