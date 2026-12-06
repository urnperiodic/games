# games

## Deploying to GitHub Pages

The workflow in `.github/workflows/deploy.yml` publishes the repository root,
including its HTML games and their static assets, to GitHub Pages whenever
changes are pushed to `main`. You can also start a deployment from the Actions
tab with **Deploy to GitHub Pages** → **Run workflow**.

To enable deployment, open the repository's **Settings → Pages** and set the
build and deployment source to **GitHub Actions**. The workflow publishes files
that have been committed to the repository.