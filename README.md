# Cifra — beautiful guitar tabs in the browser

A single-file mini site. Paste any guitar tab — plain text, or a raw copy from
Ultimate Guitar (spans, classes and all) — and it renders as a clean, playable
chord chart: chords aligned over lyrics, chord diagrams, tablature blocks,
transposition, auto-scroll, print, share links, and a song library.
No build step; the only script dependency (`tonal`, for chord-symbol parsing)
is vendored into `vendor/`. Runs as a plain static page, or behind the
included `server.js` for a SQLite-backed library that follows you across
machines.

![Cifra rendering "Terra" by Caetano Veloso in dark mode](screenshot.png)

## Run it locally

```bash
node server.js
# open http://localhost:8765
```

This serves the site **and** a SQLite-backed song library (`cifra.db`), shared
by every browser and machine that can reach the server — plus a `/api/import`
endpoint, so you can paste a **link** to a tab page (Ultimate Guitar, …) in
the editor and have the server fetch and extract it for you. The **+** button
(top bar or Library) does it in one step: drop a link, and the song is
imported, rendered, and saved to the library. Needs Node 22+; zero dependencies.

Any plain static server works too — the site is fully functional, but the
library then stays in each browser's IndexedDB instead of syncing:

```bash
python3 -m http.server 8765
```

(Opening `index.html` directly also works.)

## Host it

- **With the synced library** — run `node server.js` on any always-on box
  (VPS, home server, Tailscale node). `PORT=9000` picks a port;
  `CIFRA_TOKEN=s3cret` makes the library and URL import ask for that access
  key before reading or writing; `CIFRA_DB=/path/to.db` relocates the database.
- **Static only** — everything except cross-device library sync works:
  - **GitHub Pages** — push `index.html` to a repo, enable Pages on the branch.
  - **Netlify** — drag the folder onto <https://app.netlify.com/drop>.
  - **Vercel / Cloudflare Pages / S3** — deploy as a plain static site.

## What it does with a pasted tab

| Input | Output |
| --- | --- |
| A pasted link (`https://…`) | Server fetches the page; tab text is extracted (UG chord pages, plain-`<pre>` tabs, print layouts) and rendered — needs `server.js` |
| `Song title:` / `Composition:` / `Tune:` lines | Title, artist, meta chips |
| `[Verse 1]`, `[Chorus]`, … | Section headers |
| Chord lines above lyrics (`G/B    G` …) | Chords anchored over the exact syllable |
| `e|---0-2-…` blocks | Monospace tab cards, fret numbers highlighted |
| Chord-only lines | Instrumental rows |
| Any `A–G` chord (slash chords, 7ths, sus, dim…) | Voicing diagram — canonical shapes for open chords, computed fretboards for everything else |

Extras: transpose ±11 (also `[` / `]` keys), auto-scroll (Space, adjustable
speed), text size, light/dark, copy-as-text, print stylesheet, and a share
link that encodes the whole tab in the URL. The current tab is remembered in
`localStorage`. The Library keeps a song collection with add-from-link /
save / load / delete: hit **+** (top bar or Library header), paste or drop a
tab-page link, and the song is fetched, rendered, and saved in one step
(re-importing the same tab updates it instead of duplicating). Served by
`server.js` the library lives in SQLite on the server (one library, every
device, optional access key); on static hosting it stays in the browser's
IndexedDB. Saving a song you already saved updates it instead of duplicating;
delete has a two-click confirm.

## Notes

- Chord symbols are parsed with [tonal](https://tonaljs.github.io/) — its
  browser build is vendored in `vendor/tonal.min.js` (loaded as a plain
  script, so static hosting and `file://` still work). Refresh it after a
  `npm install` bump with `npm run vendor`.
- Voicings are computed locally: chord tones from tonal feed a fretboard
  search constrained to shapes a four-finger hand can play (barres count as
  one finger). Common open shapes come from a built-in dictionary.
- Google Fonts (Fraunces / Inter / JetBrains Mono) load from a CDN with
  system fallbacks — the site works fully offline without them.
