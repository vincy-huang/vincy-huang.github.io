# Vincy Huang · Portfolio

Static build of the island portfolio. The `site/` folder is the whole website;
`.github/workflows/deploy.yml` publishes it to GitHub Pages on every push to `main`.
No build step or Node install is needed.

## Layout

```
site/
  index.html
  assets/            JS, CSS and images (relative paths, works at any URL)
  .nojekyll          tells Pages to serve files as-is
.github/workflows/deploy.yml
```

## Updating

Replace files in `site/` and push. Each push to `main` redeploys.

## References
* Adapted from [island-portfolio
](https://github.com/panggungunvibe/island-portfolio) using Claude