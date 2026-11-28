# undrgrnd-docs — state as of 2026-11-28

Documentary streaming. Single-file app (`index.html`), Vite build,
Vercel with GitHub auto-deploy on push to `master`.

## Where things stand

- 35 films. 12 stream from Bunny Stream, 7 self-host on Vercel Blob, the
  other 16 stream from archive.org. The page itself never states a count:
  the film total, year range, runtimes and "last addition" date are all
  computed from the `docs` array (see "The catalog record" below).
- **The Sick Mind of EDP445 (Mike Clum, 2026) is live and featured** — hero
  slot 1, Underground Exclusives front card, `comingSoon` removed. Its master
  came from Cory's Downloads with the moov atom at the end (the Nanook failure
  mode); the faststart remux lives at `D:\Dev\_h264` with the others.
- Every poster is a frame from its own film, served from `public/assets`.
  No third-party image hosts anywhere.

## What the 2026-11-28 sweep changed, and why

Found by playing every film in a real browser rather than trusting HTTP 200:

- **Nothing in the catalog was dead.** All 31 primaries, all 7 second copies
  and every source link resolved. Four films were added (32 to 35).
- **Every player control was unreachable.** The big play button was a
  full-size invisible `<button>` stacked above the control bar, so a click on
  the scrubber, volume or fullscreen only toggled play. Stacking order is now
  picture, play button, loading note, control bar, error panel.
- **Chrome was failing six Bunny films.** Chrome now answers "maybe" to
  `canPlayType('application/vnd.apple.mpegurl')`, which moved it onto the
  built-in HLS path, and that path dies on Bunny's single-rendition playlists
  with `ERR_CONTENT_DECODING_FAILED` (ids 4, 5, 11, 28, 30, 31). Three of
  those have no second copy, so they showed the error panel. Only Apple's
  browsers take the built-in path now; everything else uses hls.js again.
- **The hls.js path had three bugs of its own** (Firefox, and Chrome again
  now): leaving a Bunny film made the hidden player switch to the fallback
  copy and keep playing it behind the browse page; opening a Bunny film
  after an mp4 raised the error panel; and the next film opened started
  partway through. One cause: an empty `<source>` child raised an `error`
  event every time the element was cleared, and that was read as a dead
  stream. The `<video>` has no permanent `<source>` any more, and every
  failure path checks `playbackActive` first.
- **The licence row said "Public Domain" for every film**, including the
  eight that are not (14 and 20 to 26). It is now per film and hidden when
  the status is not certain.
- **Addresses work.** `#watch-25`, `#about`, `#journalist` and `#legal` open
  what they name, and the browser's Back returns to the same scroll position
  in the catalog. Before, the hash was written and never read.
- **The service worker no longer proxies the films.** It answered every GET,
  cross-origin media included; it now leaves other origins and range
  requests to the browser.
- **The nightly check had been switched off by GitHub** on 2026-11-19 for 60
  days without a commit (`disabled_inactivity`). The workflow now re-enables
  itself on every scheduled run. **It still has to be switched back on once
  by hand**: `gh workflow enable check-links.yml --repo hepler1394/undrgrnd-docs`.

Still open, and Cory's call:

- **Rights.** Ids 20 to 26 are copies of YouTube uploads held on Blob (TV
  broadcasts, a court deposition, two Mike Clum films). Id 14, the 1994
  Satanic cults tape, ends on "copyright 1994 Lenny Magill, all rights
  reserved" despite its archive.org listing. None is labelled public domain
  any more; whether they stay is not a code decision.
- **Not seen on a real iPhone.** The touch controls, phone search and
  fullscreen fallback were exercised in an emulated phone only.

## The catalog record

Each film is one object in `docs` in `index.html`:

- `title` is the film's own title. Nine films carried invented house titles
  ("Before the Fall" for A Trip Down Market Street, and so on) and invented
  maker names ("Propaganda Vault"). The real ones are restored; the old house
  titles live on in `aka` so search still finds them.
- `creator` is checked against the film's own credits; `role` replaces
  "Directed by" where that would be wrong.
- `durationSec` is measured from the file. Do not type a runtime: the label
  is derived from it, and `check-links.mjs` compares it with the file.
- `added` is the date the film entered the catalog. "Latest additions" and
  the "last addition" line come from it.
- `license` only where certain. No field, no licence line on the page.

To add a film: confirm the rights, load the mp4 in a browser and scrub it,
pull a 640x360 frame into `public/assets`, add the record with today's
`added` date. Every count on the page follows.

## Media hosting: Bunny Stream and Vercel Blob (2026-09-19)

Three hosts, on purpose:

- **Bunny Stream library 757324**, 12 films, adaptive HLS at
  `https://vz-c0995941-cab.b-cdn.net/{GUID}/playlist.m3u8`. This is where
  new films should go. The account is prepaid and funded — **a zero balance
  403s the whole library, which is exactly how the August trial died**, so
  keep a low-balance alert on it.
- **Vercel Blob** `undrgrnd-media` (`store_5VUcHcm1Ey9QVTDq`, public, iad1),
  7 films, under
  `https://5vuchcm1ey9qvtdq.public.blob.vercel-storage.com/videos/`. Serves
  byte ranges (206), faststart verified at upload time.
- **archive.org**, 16 films, hotlinked and therefore the least durable.

**Every film that moved keeps its previous URL as `fallbackVideo`.** If a
host dies the player swaps to that copy once per film per visit rather than
showing the error panel. This is the specific defence against a repeat of
2026-08-25, when the Bunny trial lapsed and all 6 zone films 403'd at once.
Do not strip those fields to tidy the catalog.

Two Bunny settings that matter:

- **"Block direct url file access" is ON.** Any request without a `Referer`
  gets a 403. Browsers always send one, so playback is fine, but anything
  server-side (`check-links.mjs`) must set one explicitly or every Bunny
  film reads as dead.
- Token auth is off and the allowed-domains list is empty, so localhost and
  Vercel previews work with no extra configuration.

**hls.js is loaded lazily** from jsDelivr, for every browser except Apple's
(Safari and everything on iOS take the built-in path). It attaches through
MSE, which sets the `<video>` element's own `src` to a `blob:` URL;
`unloadPlayer` clears that and removes any `<source>` child, because a
`<video src>` beats its `<source>` children and a stale blob silently breaks
every mp4 loaded afterwards, the `fallbackVideo` path included.

**Orphaned and safe to delete:** Bunny **Storage** zone `undrgrnd-docs`
(6 films, 2.52 GB, replicated, pull zone `undrgrnddocs.b-cdn.net`). Left
from the August trial; nothing in the catalog references it and every file
in it also exists on Vercel Blob and at `D:\Dev\_h264`. Pending Cory's go.

**Cloudflare hosts nothing.** DNS only, Free plan, zero subscriptions —
no R2 (never enabled), no Stream (not subscribed), no Pages, no Workers.
Audited 2026-09-19; stop re-investigating this.

To publish a new master:

    npx vercel blob put <file.mp4> --pathname "videos/<slug>.mp4" \
      --content-type video/mp4 --access public --multipart --rw-token <token>

The token is `BLOB_READ_WRITE_TOKEN` in `.env.local` (repopulate with
`vercel env pull`). Check moov placement first; remux with
`ffmpeg -c copy -movflags +faststart` if it sits after mdat.

Never-built infrastructure, for the record: `media.undrgrnddocs.com` never
had a DNS record and Cloudflare R2 was never provisioned — no R2 keys exist
on the Vercel project. `api/r2-upload-url.js` (the creator upload flow) still
assumes R2 and is therefore unconfigured; if creator uploads ever ship, point
that endpoint at Blob instead.

The player-error panel links the original copy for every film (derived from
the archive.org URL where no `sourceUrl` is set), and the YouTube-embed
auto-fallback still guards the seven films taken from YouTube. Embed
verdicts cannot be trusted from headless Chrome or the preview pane (both
return YT error 150 for everything); only a normal browser tells the truth.

- **YT Grabber 403, diagnosed deeper (2026-08-12):** yt-dlp's n-challenge
  solver was missing; it is now enabled (`--js-runtimes node
  --remote-components ejs:github` — the EJS lib is cached). Challenges
  solve, and the googlevideo media servers STILL 403 every client,
  confirming an IP-level block, not tooling. `--cookies-from-browser` is a
  DEAD END on this machine for both Chrome and Edge: tested with Chrome
  fully closed (0 processes) and it fails on App-Bound Encryption
  (Chrome 127+, yt-dlp issue 10927) — do not retry. Working paths:
  a one-time cookies.txt export via the "Get cookies.txt LOCALLY"
  extension (then `yt-dlp --cookies <file>`), or fetching from a
  different network.

- H.264 masters are at `D:\Dev\_h264` (3GB with the EDP445 film). If the
  Blob store is ever lost, re-uploading is minutes rather than a re-transcode.

## Things worth knowing before changing anything

- **Deploys happen on push.** The git integration is live and production
  tracks `master`. It is not CLI-only, despite what the deployment list
  looks like: the Username column shows the project owner, not the trigger.
- **archive.org items disappear.** Seven died in a fortnight, two more died
  mid-session. The nightly check (09:17 UTC) opens a `catalog-health` issue
  when one confirms dead and closes it on recovery.
- **A healthy HTTP status does not mean a film plays.** Nanook returned 200
  and would not play: its moov atom sat after mdat. The checker tests for it.
- **archive.org storage nodes drop out.** The checker reports those as
  warnings, never broken, so a live film is never swapped out over a blip.
- **Cards are activated by delegation** on `data-doc-id`, not inline
  handlers.
- **Card posters must never be hidden with `display: none`.** The shimmer
  state once did that while the imgs were `loading="lazy"`; a hidden img has
  no layout box, so Chrome deprioritized or skipped the fetch and cards sat
  as blank shimmer indefinitely (Cory saw it on prod, 2026-08-27). The fix:
  shimmer hides with `opacity: 0` and card posters load eagerly — the whole
  poster set is ~480KB, cheaper than one second of hero video.
- **Playback is auth-gated** (`checkPlatformAuthForPlayback` in
  `src/platform.js`): openDetail requires a signed-in Firebase user, except
  entries flagged `freeToWatch: true` (currently only The Sick Mind of
  EDP445, per Cory 2026-08-27). For player tests on gated films, stub the
  check to `() => true` in the page rather than minting test accounts.
- **Headless screenshots freeze entry animations at frame 0.** The payout
  chart looks like a collapsed spike in a headless capture; its computed
  point geometry spans the full axis. Check `getDatasetMeta(0).data`
  coordinates before calling a chart broken. (Headless Chrome with
  puppeteer-core is how the site was finally seen, after the Browser pane
  refused to composite — that path works and lives in the session notes.)

## Open, none urgent

- The creator dashboard and its invented sample figures are gone from the
  page; the unused React scaffold under `src/` is gone from the repo.
- YouTube 403s downloads from this IP. yt-dlp is current (2026.07.04) and
  cookies and five player clients were all refused, so YT Grabber cannot
  fetch new videos until that clears.
- ~~Nothing in the visual pass has been seen~~ Resolved 2026-08-12: the site
  was rendered and reviewed via headless Chrome (screenshots sent to Cory).
  The review surfaced and fixed three real defects: the keyboard handler
  referenced an undefined `detailView` so every keypress threw and player
  shortcuts never worked; five poster jpgs (Montel, Deposition, Town Meeting,
  Predicting Everything, Running for POTUS) were byte-identical copies of one
  frame, now each a real frame from its own film; More Like This was filled
  once at render time so films recommended themselves, now per-film,
  same-genre first. Cory has not yet passed judgment on the look itself —
  the Upload page's glitch-styled headline diverging from the didone system
  is the one taste question worth asking him.
