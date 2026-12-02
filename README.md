# Vincy Huang · Portfolio

Static build of the island portfolio. The `site/` folder is the whole website;
`.github/workflows/deploy.yml` publishes it to GitHub Pages on every push to `main`.
No build step or Node install is needed.

## Deploy

1. Create an empty repo on GitHub (no README, no .gitignore).
   - Named `vincy-huang.github.io` → site lives at https://vincy-huang.github.io/
   - Any other name, e.g. `portfolio` → https://vincy-huang.github.io/portfolio/
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/vincy-huang/REPO-NAME.git
   git push -u origin main
   ```

3. In the repo: Settings → Pages → Build and deployment → Source → **GitHub Actions**.
4. Open the Actions tab. If the first run failed because Pages wasn't on yet,
   click it and choose "Re-run all jobs". The finished run shows the live URL.

## Updating

Replace files in `site/` and push. Each push to `main` redeploys.

## Layout

```
site/
  index.html
  assets/            JS, CSS and images (relative paths, works at any URL)
  .nojekyll          tells Pages to serve files as-is
.github/workflows/deploy.yml
```
