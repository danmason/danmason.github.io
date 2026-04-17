# Danmason GH Pages - Astro Starter

Basic README here - link to the webpage: https://danmason.github.io/

## Deployment

Deployment of the site is handled by the `deploy.yml` workflow in the `.github/workflows` directory. 
- This workflow is triggered on pushes to the `main` branch, and it builds the site and deploys it to GitHub Pages. 
- This is to allow it to build the astro site and deploy it to GitHub Pages - skipping the usual GitHub Pages deployment from the `main` branch, which would not work with the Astro build process.

## Astro Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |


## Useful links

- Astro documentation: https://docs.astro.build
- Tailwind documentation: https://tailwindcss.com/docs/installation

## Credits

Original template for setting up astro on github pages downloaded and modified from: https://github.com/hkbertoson/github-pages 
