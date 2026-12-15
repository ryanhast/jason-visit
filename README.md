# Most wonderful weekend of the year

A single-page Halloween weekend itinerary, built as a going-away present for a friend heading to NYC for the Village Halloween Parade — Thursday Oct 29 through Monday Nov 2, 2026. Pure static HTML, one animated cover and a monospace itinerary per day. Open and scroll.

**Live:** [jason-visit.vercel.app](https://jason-visit.vercel.app/)

![Ghost over the New York skyline — hero](docs/screenshots/01-hero.png)

## Why it exists

Follow-up to [`nyc-2026`](https://github.com/ryanhast/nyc-2026), same idea: a plain-text list of reservations is forgettable; a page that *feels* like October in New York — orange sky, white ghost, a typewriter grid of the weekend — is something you open a second time.

## Design notes

- **Animated ghost cover** — a short looping `.webm` / `.mp4` of a hand-drawn ghost drifting up over the Empire State silhouette (with a `.jpg` fallback for OG previews and old browsers). Centered portrait aspect; bleeds to the Halloween-orange background on wider viewports.
- **Monospace day cards** — each day (THU / FRI / SAT / SUN / MON) gets its own full-screen view: a time column on the left, titles + addresses + notes on the right, hairline dotted rules between items. Yellow card on black for Saturday; theme shifts per day.
- **Bottom tab strip always visible** — one chip per day, plus NYC for the cover. Jumping between days is one tap; the active chip inverts.
- **No build, no framework** — one `index.html`, plus the cover media and favicons. Everything inline.
- **Deploys to Vercel** on push to `main`.

![Mobile view — the ghost cover fills the screen](docs/screenshots/02-mobile.png)

## Run it

No dependencies, no build:

```bash
open index.html
# or serve it:
python3 -m http.server 4569 && open http://localhost:4569
```

To make your own: change the `<section data-i="N">` blocks inside `index.html` — one per day — and swap `cover.jpg` / `cover.mp4` / `cover.webm` for your own cover art.

## License

MIT. See [LICENSE](LICENSE).
