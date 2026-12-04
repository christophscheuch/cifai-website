# cifai-website

Quarto version of the CIFAI (Civic Financial Analysis with AI) website.

## Structure

- `index.qmd`: page content
- `styles.css`: site styles (Quarto runs in `minimal` mode, so no Bootstrap)
- `_includes/`: fixed navigation header and extra `<head>` tags
- `assets/`: Space Grotesk font (SIL OFL 1.1, see `assets/fonts/OFL.txt`) and cover image

## Preview locally

```bash
quarto preview
```

## Deploy

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and deploys `_site/` to GitHub Pages.
In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.
