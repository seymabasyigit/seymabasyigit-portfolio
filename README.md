# Şeyma Başyiğit — Portfolio

Static portfolio site (plain HTML, CSS and JavaScript — no build step).

## Files
- `index.html` — homepage
- `portfolio.html` — Portfolio Archive
- `assets/` — project covers, About photos and the CV (PDF)
- `.nojekyll` — tells GitHub Pages to serve the files as they are

## Publish on GitHub Pages
1. Create a repository and upload everything in this folder to the repository root (keep the `assets` folder).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<username>.github.io/<repository>/`.

All links are relative, so the site works from a repository sub-path or a custom domain. Fonts load from Google Fonts.

## Preview locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder.
