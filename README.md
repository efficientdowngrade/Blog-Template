# Blog template

A dark Astro blog with a date calendar, post previews and cover thumbnails.

## Run it
You need Node.js 22.23.4 or newer.

    npm install
    npm run dev

## Make it yours
- Title and description: `src/consts.ts`
- Site address: `site` in `astro.config.mjs`
- Project name: `name` in `wrangler.jsonc`
- Posts: `src/content/blog/` (delete `example-post.md`)
- About page (`/about`): `src/pages/about.astro`
- Header: `src/components/Header.astro`
- Colours: the end of `src/styles/global.css` and the header file

## Publish
Push to your own GitHub repository, then import it in Cloudflare under Workers & Pages.
Build command: `npm run build`. Deploy command: `npx wrangler deploy`.

## Write in the browser (optional)
Open your repository at https://app.pagescms.org. `.pages.yml` is already set up.

## Credits
Based on the official Astro blog starter. Stylesheet based on Bear Blog (MIT).
