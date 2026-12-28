# cogmenta

Cogmenta marketing site — built as a static HTML/CSS/JS site and deployed to GitHub Pages.

Live: https://cogmenta.tech/

## Pages

| Path | What it holds |
| --- | --- |
| `/` | Hook, three pillars, pilot numbers, vision (decentralized expertise), links to the other pages |
| `/product/` | Problem, how it works, the layer stack, where it runs, results, comparison, pilot |
| `/technology/` | Dual loop and research, context scaling law, LawFlow |
| `/team/` | Hidden since 2026-12-28; redirects to `/` (the old page is in git history) |
| `/jobs/` | Full job descriptions for the open roles |
| `/pricing/` | Capture kit and LoOP Work plans |

The site is English only; `/ko/` is a redirect to `/` so old links keep working. A new top-level folder must also be added to the `cp -R` line in `.github/workflows/deploy.yml`, or it will not be deployed.

## Local development

```bash
npm run dev
```

Serves the site at http://localhost:3000.

## Deployment

Pushes to `main` are deployed automatically by `.github/workflows/deploy.yml`.
