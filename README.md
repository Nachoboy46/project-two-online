# Project Two Online

A Magic: The Gathering card search and deck-list project built with Vite. The web app is in `projectTwoVite/`; the `Proposal/` directory contains the project proposal and sketches.

## Run locally

```sh
cd projectTwoVite
npm ci
npm run dev
```

To create a production build locally, run `npm run build` in `projectTwoVite/`.

## GitHub Pages

The site is configured for the `project-two-online` repository URL. To publish it:

1. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Open **Actions → Deploy to GitHub Pages**, choose the `main` branch, and select **Run workflow**.

The workflow is manual-only; pushing changes does not deploy the site automatically.
