# gh-deployment-workflow

A simple static website deployed to GitHub Pages using GitHub Actions.

## What it does
- `index.html` is a basic page that says "Hello, GitHub Actions!"
- Every push to `main` that changes `index.html` automatically deploys the site to GitHub Pages.
- Pushes that don't touch `index.html` (e.g. README edits) do not trigger a deploy.

## How it works
The workflow lives in `.github/workflows/deploy.yml`:
1. **Trigger:** push to `main`, filtered to changes in `index.html`
2. **Checkout:** pulls the repo onto a GitHub-hosted runner
3. **Upload:** packages the site as a Pages artifact
4. **Deploy:** publishes it to GitHub Pages

## Live site
https://llNitishAnandll.github.io/gh-deployment-workflow/

## Project idea
From the roadmap.sh DevOps projects: https://roadmap.sh/projects/github-actions-deployment-workflow

