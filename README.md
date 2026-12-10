# Justin F. Bates — Portfolio

Static site, no build step. Plain HTML/CSS/vanilla JS.

## Folder structure

```
Portfolio Site/
  index.html                 home: hero → project card grid → about → contact
  youtube-studio.html        one page per project (same template), in card order
  tracksprites.html
  plastic-reset.html
  trading-bot.html
  basecamp.html
  pt-survival-kit.html
  no-ego-club.html
  crafted-by-francisco.html  (automation retired Dec 2026)
  francis.html               (retired Dec 2026)
  css/style.css
  js/script.js               mobile nav, project galleries, lightbox
  assets/Justin-Bates-Resume.pdf
  assets/shots/              screenshots + card covers (cover-*.jpg)
```

Each project page follows the same layout: title + one-line pitch, quick facts, image gallery,
The challenge / What I built / Results / Built with, the full feature list, then Previous/Next.
The pages are generated from one data file, so ask Claude to regenerate them rather than hand-editing nine files.

## Screenshots (assets/shots)

Refreshed 30 Sep 2026; updated 10 Dec 2026.

- Francis: `francis-architecture.jpg` and `etsy-studio-pipeline.jpg` (diagrams), plus
  `francis-ui.jpg` (the local dashboard rendered with sample data, since the real one only runs on localhost)
- Crafted by Francisco (Etsy): `etsy-banner / -custom-number / -reel-happy / -sunrise-ridge / -beanie / -coffee-denial .jpg`
- Plastic Reset: `plasticreset-home / -quiz / -score / -shop / -guide / -news .jpg`
- TrackSprites: `tracksprites-collection / -map / -guide / -trade / -leaderboard / -mobile .jpg`
  (collection, map, guide and mobile re-shot 10 Dec 2026; player names on the leaderboard shot are blurred on purpose;
  `tracksprites-codes.jpg` is no longer used because Epic retired the codes)
- YouTube Studio: `yt-lth-aquarium / yt-lth-coffee / yt-money-costco / yt-money-chart / yt-tat-sounds / yt-tat-bigsmall .jpg` (thumbnails and a scene from the channels)
- No Ego Club: `noego-ego-controls / -you-are-not / -ego-vs-soul / -ebook .jpg` (Canva exports) + `noego-workbook.png`

Card covers: `cover-etsy.jpg`, `cover-noego.jpg`, `cover-youtube.jpg` (collages), `cover-trading.jpg` (re-rendered 10 Dec 2026), `cover-ptkit.jpg`,
`cover-basecamp.jpg` (rendered illustrations; Basecamp's is a concept mockup).


## Update log

- 10 Dec 2026: current job is AHS Staffing (About); contact line no longer says open to roles; Francis and the Etsy
  automation marked retired; Trading Bot rewritten for the three-sleeve paper portfolio (929 tests); TrackSprites updated
  to 359 variants across four seasons and its automation pipeline; new pages for YouTube Studio (featured) and Basecamp.

## Brand notes

- It's **Plastic Reset**, not "The Plastic Reset" (the brand dropped the "The").
- The tracker's brand is **TrackSprites** and it's live at **tracksprites.com**.

## Content sources

The case studies are based on the live apps (theplasticreset.com, tracksprites.com), the Replit
source for each project, Canva brand assets (Plastic Reset, No Ego Club), and the Trading Bot's
development history. Give the copy an edit pass for tone before publishing.

## Live site

https://batesj918.github.io, served from the public repo `batesj918/batesj918.github.io` (branch `main`, root).
To update it, upload changed files to the same paths in the repo. Pages rebuilds in about a minute.

## Deploy — GitHub Pages

1. Push this folder's contents to a GitHub repo root.
2. Settings → Pages → Source → Deploy from a branch → `main`, `/ (root)`.
3. Live at `https://<username>.github.io/<repo-name>/`.

## Deploy — Vercel

Import the repo at vercel.com → Framework preset **Other** → no build command, output = root.
