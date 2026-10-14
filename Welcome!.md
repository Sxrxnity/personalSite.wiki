Danny's personal website, built with [Astro](https://astro.build) and deployed on [Vercel](https://vercel.com).

## Pages

| Tab | Route | Source | What's there |
|-----|-------|--------|--------------|
| Home | `/` | `src/pages/index.astro` | A greeting that cycles through languages, plus a small animated neural network |
| Interests | `/interests/` | `src/pages/interests/index.astro` | Reading, Tetris (live TETR.IO standings), Poker, Piano, Quotes |
| Articles | `/academics/` | `src/pages/academics/` | Long-form writing; also `courses.astro` and `research.astro` |
| Media | `/media/` | `src/pages/media.astro` | TV shows, channels and more, with covers |
| Music | `/music/` | `src/pages/music.astro` | Music picks (same grid as Media) |
| Contact Me | `/contact/` | `src/pages/contact.astro` | Social links |

The tabs are defined in `src/layouts/Layout.astro`, which every page uses.

## Project layout

```
src/
  pages/        one file per route
  layouts/      Layout.astro: shared shell and top nav
  components/   MediaGrid.astro: cover grid used by Media and Music
  lib/          tetrio.ts: fetches TETR.IO standings
  data/         quotes.txt: quotes for the Interests page
public/
  covers/       book covers (Reading)
  media-covers/ covers for Media and Music
  tools/        icons for the tool cards in Articles
  fonts/        Barlow Condensed
```

## Getting started

```bash
npm install
npm run dev      # local dev server at http://localhost:4321
npm run build    # production build into dist/
npm run preview  # serve the build locally
npm run check    # fails if any line in src/ is over 140 characters
```

## Editing content

Most content lives as plain data at the top of each page, so editing usually doesn't mean touching markup.

- **Quotes:** add to `src/data/quotes.txt`. Separate quotes with a blank line; a quote can wrap over several lines.
- **Media / Music:** add an item `{ title, blurb, cover }` to `groups` in `media.astro` or `music.astro`, and drop the image in `public/media-covers/`.
- **Articles:** add an entry to `articles` in `src/pages/academics/index.astro`. The comment at the top of that file lists the supported blocks (boxes, numbered steps, tool cards, footnotes).
- **Books:** covers go in `public/covers/`.
- **Contact links:** edit `links` in `contact.astro`.

## The one dynamic route

Everything is prerendered at build time except `/api/tetra-standings.json` (`src/pages/api/tetra-standings.json.ts`). It proxies TETR.IO, since the browser can't call `ch.tetr.io` directly, and is cached on Vercel's CDN for 5 minutes.

## Deployment

The site is hosted on Vercel and uses the `@astrojs/vercel` adapter. Work happens on feature branches and is merged into `main` by pull request.

