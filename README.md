# Silicon Nomad

Personal website built with Astro and deployed to GitHub Pages.

## Local development

```sh
npm ci
npm run dev
```

Build and preview the static site locally:

```sh
npm run build
npm run preview
```

## Deployment

The site is served by nginx on an Alibaba Cloud ECS instance at
<https://siliconnomad.cn>. Pushing to `main` builds the site with GitHub
Actions (`.github/workflows/deploy-ecs.yml`), force-pushes the built `dist/` to
the `ecs-dist` branch, and the server picks it up within 15 minutes.

See [`docs/DEPLOY_ECS.md`](docs/DEPLOY_ECS.md) for the server layout, the
publish script, rollback, certificate renewal, and troubleshooting.

The GitHub Pages workflow (`.github/workflows/deploy.yml`) is still present but
is no longer the production target.

## Articles

Add Markdown articles under `src/content/articles/`. See
[`docs/ADDING_ARTICLES.md`](docs/ADDING_ARTICLES.md) for the frontmatter format.
