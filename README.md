# GeoPulse 3D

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

## Accessibility

- Skip link, visible focus rings, `scroll-margin-top` on every anchor.
- The globe is a focusable control: arrow keys rotate, `Home` resets, `Enter` opens the plate nearest the centre. Every plate is also a button in the Plates grid, so nothing is gesture-only.
- The globe spin, the ticker, the pulse loops and the plate scanlines all stop from one control (`Pause motion`) and start paused when the system asks for reduced motion.
- Body copy meets AA on both the bone and ink themes.

## Deploy

Push to a Vercel project; the repository is a plain static site, so no build command is needed.

```bash
vercel deploy --prod
```

`vercel.json` sends `Cache-Control: immutable` for `/assets/*` and a day of `s-maxage` with a week of `stale-while-revalidate` for the HTML, plus `nosniff`, `SAMEORIGIN` and a restrictive `Permissions-Policy`.

## Credits

- Land geometry: [Natural Earth](https://www.naturalearthdata.com/) 1:110m, via [world-atlas](https://github.com/topojson/world-atlas).
- Type: [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif), Instrument Sans and IBM Plex Mono, all under the SIL Open Font License.
- Built with the [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) and the skills in `.agents/skills/`.

All plate captions, coordinates and series names are placeholder editorial. Replace them with the channel's own copy before publishing.
