# GeoPulse 3D

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://dash.cloudflare.com/?to=/:account/workers-and-pages/create/deploy-to-workers&repository=https://github.com/vendova/forgeopulse/tree/main)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvendova%2Fforgeopulse&project-name=geopulse-3d&repository-name=forgeopulse)

A site for the geography channel [@geopulse.3d](https://www.instagram.com/geopulse.3d/): an interactive globe, a row of generative "plates", and the copy that explains them.

The whole thing is static. No framework, no build step, no dependencies at runtime.

## Run it

```bash
python3 -m http.server 12000
```

Then open <http://localhost:12000>.

## What is here

```
index.html              markup for all six sections
assets/css/style.css    design tokens, layout, components
assets/js/content.js    all copy and plate data: edit this first
assets/js/globe.js      dot-matrix globe, drag/pin interaction
assets/js/plates.js     the generative plate engine (5 renderers)
assets/js/main.js       rendering, scroll spy, modal, routing, clock
assets/data/land.js     land dots, int16 lon/lat pairs, base64
assets/data/coast.js    coastline rings for the plate maps
assets/fonts/           self-hosted Instrument Serif / Sans, IBM Plex Mono
assets/img/og.jpg       1200x630 social card
vercel.json             caching and security headers
```

### Editing content

Everything visible is in `assets/js/content.js`: the nine plates (title, place, coordinates, series, caption), the four series, the three process steps, the ticker and the spec table. Add a plate by appending an object with a unique `id`; the grid, the modal, the globe pins and the series counts follow automatically.

### The plate engine

Each plate is drawn on a canvas at 2x the CSS size. Five renderers are available through `kind`:

| `kind` | What it draws |
| --- | --- |
| `coast` | quarter-degree map with land dot-fill, coastlines, graticule, scale bar |
| `contour` | marching-squares elevation contours from value noise |
| `blocks` | isometric city, one extruded cell per footprint |
| `strata` | ice or rock section as horizontal bands |
| `ridge` | layered ridge silhouettes under a raking light |

Plates render lazily when they scroll into view, then re-render on resize. All of them are deterministic: the same `id` and index always produce the same image.

## Weight

Measured on a throttled Chromium profile: 400 kbps, 300 ms RTT, 4x CPU slowdown, 1366x768 at DPR 2, cold cache. That is harsher than a good 3G phone and it is the profile the numbers below come from.

| | Before | After |
| --- | --- | --- |
| Load event | 5.7 s | 3.1 s |
| First contentful paint | 2.0 s | 1.8 s |
| Requests at load | 13 | 10 |
| Bytes at load | 165 KB | 119 KB |
| Canvas memory at load | 60.5 MB | 13.6 MB |
| Canvas memory, peak while reading | 68.1 MB | 23.5 MB |
| JS heap | 5.5 MB | 3.2 MB |

What the first view actually costs, compressed:

| | Transfer |
| --- | --- |
| HTML | 4.7 KB |
| CSS | 8.5 KB |
| JS, four files | 20 KB |
| Land dot field | 23.4 KB |
| Four font faces | 64 KB |
| **Total** | **~121 KB** |
| Coastline detail | 19 KB, fetched when the page is idle or when the first map plate is reached |

How it is kept there:

- **Fonts.** Four faces instead of seven: the sans italic and mono 600 were never used, and one IBM Plex Mono weight now declares the whole 400 to 600 range, so three files do the work of six. All faces are subset to the glyphs the page can show. Only the two serif faces are preloaded.
- **Coastlines are not in the document.** `coast.js` is injected on `requestIdleCallback`, or immediately before the first map plate paints. The globe listens for it and redraws.
- **Plates paint on demand.** A plate renders when it comes within 260 px of the viewport, is capped at 900,000 device pixels, and releases its backing store (`canvas.width = 0`) once it is 1600 px away. The default 2x device ratio wanted 9.6 MB per plate.
- **The process diagram reuses its canvas.** It used to resize the canvas every animation frame, which reallocates the buffer, 60 times a second.
- **The globe** caps its buffer at 1.5 M device pixels and stops its loop when it leaves the viewport.

## Accessibility

- Skip link, visible focus rings, `scroll-margin-top` on every anchor.
- The globe is a focusable control: arrow keys rotate, `Home` resets, `Enter` opens the plate nearest the centre. Every plate is also a button in the Plates grid, so nothing is gesture-only.
- The globe spin, the ticker, the pulse loops and the plate scanlines all stop from one control (`Pause motion`) and start paused when the system asks for reduced motion.
- Body copy meets AA on both the bone and ink themes.

## Deploy in one click

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://dash.cloudflare.com/?to=/:account/workers-and-pages/create/deploy-to-workers&repository=https://github.com/vendova/forgeopulse/tree/main)

The button clones this repository into your Cloudflare account, runs `wrangler deploy` and gives you a `*.workers.dev` URL. Nothing to configure: the site is static, so the Worker serves files and runs no code.

### What makes it work

| File | Job |
| --- | --- |
| `wrangler.jsonc` | declares a Worker with static assets served from the repo root |
| `.assetsignore` | keeps the repository furniture (git, skills, configs) out of the upload |
| `_headers` | one hour for scripts and data, immutable for fonts and images, revalidate for HTML, plus `nosniff`, `SAMEORIGIN` and a `Permissions-Policy` |
| `package.json` | `wrangler` as the only dependency, with `dev` and `deploy` scripts |

### From your own terminal

```bash
npm install
npx wrangler login
npm run deploy          # https://geopulse-3d.<subdomain>.workers.dev
npm run dev             # local preview on :8787
```

### Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvendova%2Fforgeopulse&project-name=geopulse-3d&repository-name=forgeopulse)

The button imports the repository into your Vercel account. Because there is no build step, Vercel serves the files as they are: leave the framework preset on *Other*, the build command empty and the output directory as the root.

From your own terminal:

```bash
npx vercel deploy --prod
```

`vercel.json` adds the same caching and security headers there, with a day of `s-maxage` and a week of `stale-while-revalidate` for the HTML.

Asset filenames are not content-hashed, so scripts and data are cached for an hour rather than a year: edit `content.js`, deploy, and a returning reader picks it up on their next visit. Fonts and images never change under the same name and keep the long cache.

## Credits

- Land geometry: [Natural Earth](https://www.naturalearthdata.com/) 1:110m, via [world-atlas](https://github.com/topojson/world-atlas).
- Type: [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif), Instrument Sans and IBM Plex Mono, all under the SIL Open Font License.
- Built with the [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) and the skills in `.agents/skills/`.

All plate captions, coordinates and series names are placeholder editorial. Replace them with the channel's own copy before publishing.
