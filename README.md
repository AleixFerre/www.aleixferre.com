# Aleix Ferré Portfolio

This is the source code for my personal portfolio website, [www.aleixferre.com](https://www.aleixferre.com). It showcases my projects, experience, and skills.

The site is built with [Astro](https://astro.build) as fully static pages, with SCSS styles and a few small client scripts (star background, tab transitions, project gallery lightbox and Lordicon icons).

## Requirements

- [Node.js](https://nodejs.org) 24 (see `.nvmrc`)
- [Bun](https://bun.sh)

## Commands

| Command | Description |
|---|---|
| `bun install` | Install dependencies |
| `bun run dev` | Start the dev server at http://localhost:4321 |
| `bun run build` | Type-check with `astro check` and build the static site into `dist/` |
| `bun run preview` | Serve `dist/` at http://localhost:4321 to test the production build |
| `bun run format` | Format the repo with Prettier |
| `bun run format:check` | Report files that Prettier would change, without writing them |
| `bun run lint` | Lint TypeScript and Astro files with ESLint |
| `bun run test` | Run the Vitest unit tests (`src/**/*.test.ts`) once |

## Project structure

| Path | Contents |
|---|---|
| `src/pages/` | One page per route: `/`, `/projects`, `/projects/<id>`, `/about`, `/contact` |
| `src/layouts/` | Base HTML head and the tab shell shared by every page |
| `src/components/` | Reusable components (gallery, images, metrics, star background) |
| `src/content/projects/` | One YAML file per project, loaded as a content collection (schema in `src/content.config.ts`) |
| `src/data/` | Site metadata, tabs, home, about and contact content, as plain TypeScript |
| `src/assets/` | Profile, project, company logo and flag images, resized and optimized at build time by Astro's `<Image>` |
| `public/assets/` | SVG icons, Lordicon animations, the CV, the favicon and the social preview image, served as `/assets/...` |
| `src/lib/assets.ts` | Image widths, sizes and quality, and the responsive background helper |
| `src/lib/dates.ts` | Month, age, years-since and duration formatting (UTC) |
| `src/lib/navigation.ts` | Current-link matching shared by the server render and the client router |
| `src/lib/breakpoints.ts` | Mobile breakpoint shared by the Astro config, SCSS and responsive images |

## Adding a project

1. Add the `.webp` logo, background and screenshots under `src/assets/projects/<id>/`.
2. Add `src/content/projects/<id>.yaml` (the file name is the URL id) with image paths relative to it (`../../assets/projects/<id>/...`). `order` sets the position in the lists, `highlight: true` makes the card wide on `/projects`, and `keepOriginalScreenshots: true` serves the screenshots unresized.
3. To show it on the home page, add its id to `featured` in `src/data/home.ts`.

## Deployment

GitHub Pages publishes the site from GitHub Actions (Settings > Pages > Source: GitHub Actions), with the custom domain `www.aleixferre.com` set in those settings.

Every push to `main` deploys the site: the [Deploy workflow](.github/workflows/deploy.yml) checks the code, builds it, uploads `dist/` and publishes it with [`actions/deploy-pages`](https://github.com/actions/deploy-pages), which waits until the site is live. If a check fails, nothing is published and the site stays as it was. Pull requests run the same checks without publishing.

To deploy again without changes, use GitHub > Actions > Deploy > Run workflow. The `github-pages` environment only accepts deployments from `main`.

### Rollback

Revert the change on `main` (GitHub > the pull request > Revert). That push deploys the previous version.

The last Angular build, from before the migration to Astro, is kept in the `pre-astro` tag. To serve it again:

1. Push it to a branch: `git push origin pre-astro:refs/heads/gh-pages`
2. In Settings > Environments > `github-pages`, add `gh-pages` to the allowed branches.
3. In Settings > Pages, set the source to "Deploy from a branch", `gh-pages`, `/ (root)`.

To go back to Astro, set the source to GitHub Actions again, run the Deploy workflow and delete the `gh-pages` branch.
