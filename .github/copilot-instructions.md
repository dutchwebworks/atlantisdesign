## Dev environment tips

- Use `pnpm dev` to run this Astro development enviroment
- Use `pnpm preview` to preview the production build locally.
- Use `pnpm format` to format the project using the configured Prettier.
- Use Node `v26.15.1` (from `.nvmrc`). Use `nvm use` to activate it.

## Coding conventions

- In HTML write tags in lower case
- Write CSS using the BEM (Block, Element, Modifier) method
- Write CSS classes using the snake method (like `.header-login`)
- Write Javascript in modern vanilla Javascript
- Don't use frameworks or complicated libraries
- Use Prettier for code formatting

## Project conventions

- Keep pages in src/pages, reusable UI in `src/components`, shared layout code in `src/layouts`, scripts in `src/scripts`, and styles in `src/styles`.
- `@/` alias — use `@/` for all imports into `src/`, not relative paths (configured in `tsconfig.json`).
- Put static assets under public/; do not move existing legacy assets or URLs without a migration requirement.
- Manage Markdown articles and JSON lists through the collections defined in `src/content.config.ts`. Article frontmatter must include `title`, `description`, and `pubDate`.
- Use `getCollection`, `getStaticPaths`, and render for content-driven routes, following `src/pages/artikelen/[slug].astro`.
- Page metadata should be passed to Layout and include title, description, and canonical.
- Preserve the Dutch (nl) language and existing legacy content; do not rewrite old articles unless explicitly requested.
- Reusable components and new layouts should follow the existing Layout/metaData/named-slot patterns.
- Prettier settings are four-space indentation and a 150-character print width.
- No test suite is configured. Treat pnpm build as the minimum validation, and use pnpm format after substantive source changes.
- Tailwind is installed but the project uses the 960 Grid/legacy CSS from public/css/; don't switch to Tailwind utility classes unless explicitly asked.

## Production

- Use `pnpm build` to build a production version
- Netlify builds with `pnpm build` and publishes `dist`, as defined in `netlify.toml`.
