# Blog template

A dark Astro blog with a date calendar, post previews and cover thumbnails.

## What you need
- [Node.js](https://nodejs.org) 22.23.4 or newer
- [Git](https://git-scm.com)
- A free [GitHub](https://github.com) account
- A free [Cloudflare](https://dash.cloudflare.com) account

## Run it on your computer
Open a terminal in the template folder:

    npm install
    npm run dev

Open the address the terminal prints. Press `Ctrl+C` to stop.

## Things you need to change yourself
| What | Where |
| --- | --- |
| Blog title and description | `src/consts.ts` |
| Site address | `site` in `astro.config.mjs` |
| Project name (lowercase, no spaces) | `name` in `wrangler.jsonc` |
| About text (page is at `/about`) | `src/pages/about.astro` |
| Example post and picture | `src/content/blog/`, `src/assets/uploads/` |

If your title has an apostrophe, wrap it in double quotes: `"Sam's Blog"`.

## Put it online
1. Create an empty GitHub repository.
2. In the template folder, run the following with your own username and repository name:

        git init
        git add .
        git commit -m "First version"
        git branch -M main
        git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
        git push -u origin main

   Git asks for a personal access token instead of your password.
3. In Cloudflare, go to **Workers & Pages**, create an application and import your repository.
4. Use `npm run build` as the build command and `npx wrangler deploy` as the deploy command.
5. If the build reports an old Node version, add the variable `NODE_VERSION` = `24` in the build settings.
6. Copy your new address into `astro.config.mjs`, then commit and push.

Your default address includes your Cloudflare account subdomain. Check that it doesn't contain your email or name if you want to keep those private.

## Write posts
**In the browser:** sign in at [app.pagescms.org](https://app.pagescms.org), give it access to your repository and add a post under **Blog posts**. Saving publishes it.

**As a file:** add a `.md` file to `src/content/blog/`:

    ---
    title: "My post"
    description: "A short summary."
    pubDate: "2026-01-31"
    ---

    Your text here.

Then commit and push. If you also write in the browser, run `git pull` before editing on your computer.

## Change the look
Dark theme colours are at the end of `src/styles/global.css`. The header has its own colours in `src/components/Header.astro`. The home page and calendar are in `src/pages/index.astro`.

## Credits
Based on the official Astro blog starter. Stylesheet based on Bear Blog (MIT).
