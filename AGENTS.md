# Karasu stream widget (karasu-obs-widget)

A static OBS browser-source overlay that shows a Karasu player's live stats (ELO and level
progress, leaderboard rank, today's tally, last five results), plus a link-builder page.
It is hosted at `https://widget.karasu.live`. Everything runs in the viewer's browser and
there is no backend. Plain HTML/CSS/JS with no build step, no `package.json`, no tests and no CI.
Target branch: `main` on `yuv41/karasu-obs-widget`.

## Repo map
- `public/overlay.html`: the widget page (served as `/overlay`). Loads `assets/widget.css?v=1` and `assets/widget.js?v=1`.
- `public/assets/widget.js`: one IIFE containing query-param parsing, API polling, the localStorage "today" tally, rendering of the `card`/`bar` layouts, ELO count-up animations, demo data, preview `postMessage` handling and simulated results. The header comment documents the parameters.
- `public/index.html` + `assets/builder.js`/`builder.css`: the link builder. It parses a Steam ID from a profile link or raw ID, fetches once, drives the preview iframe and copies the link.
- `public/assets/fonts/` (Quantico, Oxanium + OFL texts), `karasu-mark.png`, `stardust.svg`, `public/favicon.png`.
- `deploy/deploy.sh`: rsync to the web root. `deploy/nginx.conf`: the vhost (aaPanel path noted in its header).

## Data flow and external contract
- Source: `GET https://api.karasu.live/public/v1/players/{steamId}` from `karasu-v2-api` (`src/public-api/public-api.controller.ts` and `public-api.service.ts`, branch `karasu/v2-integrated`). That endpoint accepts only `^\d{17}$` (otherwise 400) and returns 404 for an unknown player. It sends `Access-Control-Allow-Origin: *` and `Cache-Control: public, max-age=60`, and it is throttled to **10 req/min per IP**.
- Fields the widget reads: `player.{name,avatar_url}`, `elo.{current,change_24h,…}`, `leaderboard`, and `recent_matches[]` (`match_id, played_at, map, result, kills, deaths, elo_change`), plus `last_20.{kd,adr,hs_pct,win_rate,…}`. If you rename or remove any of these in the API, the widget breaks for every streamer.
- Polling: `POLL_MS` 45 s plus 0–4 s of jitter. `BACKOFF_MS` 90 s after a 429, 400/404 or network error. Data is marked stale after `STALE_MS` (4 min). The widget never polls faster, because the per-IP limit is shared by everything on the streamer's network.
- The builder iframe uses `preview=1`. It receives `kw:data` and `kw:simulate` via `postMessage` and sends `kw:ready` and size messages. Both sides check that `event.origin === location.origin`, so keep that check.
- Level ladder: `LEVEL_SIZE = 400` and `ULTIMATE = 4500` mirror `karasu-v2-web` `utils/eloTier.ts`. `LEVEL_RGB` colors are a copy too, and they have drifted (see NOTES/README). Keep thresholds and colors in sync with the web app.

## Commands
- Local: `cd public && python3 -m http.server 8080`, then `/overlay.html?demo=1`. The builder preview requests `/overlay` (extensionless), which only Nginx-style `try_files $uri $uri.html` serves.
- Syntax check (lightweight): `node --check public/assets/widget.js public/assets/builder.js`.
- Deploy (production, so get explicit approval): `./deploy/deploy.sh`. It runs `rsync -a --delete` into `/www/wwwroot/widget.karasu.live` (excluding `.well-known/`) and tries `chown www:www`. The change goes live for every OBS on its next load, because HTML is `no-cache`. Nginx and certificate changes are separate host operations.

## Invariants and gotchas
- **Bump the cache-buster** `?v=N` in `overlay.html` / `index.html` whenever `widget.*` or `builder.*` changes. `/assets/` is cached for 1 h, and fonts for 1 year (`immutable`), so give a changed font a new filename.
- Never add a server-side proxy or shared API key. The per-IP limit only works if each widget calls the API itself.
- localStorage keys are `kw:v1:<id>:<YYYY-MM-DD>` (day shifted by `daystart`), and the old days for the same id are pruned. Changing the stored shape requires a new `v` prefix (`kw:v2:`) so existing streamers' tallies don't break. Preview and demo modes must never persist.
- "Today" is computed client-side from the last five matches. `5+` marks a lower bound, so don't present it as exact.
- `id` takes the first 17-digit run in the value, so full profile links work. Keep parsing tolerant.
- An OBS browser source is Chromium (CEF) with a transparent background. Avoid features that need user interaction and keep `body` transparent. `scale` (0.5–3) and `bg` (0–100) are applied through CSS variables `--kw-scale` / `--kw-alpha`.
- Brand: dark Karasu look, Quantico for figures and Oxanium for text. Keep the fonts local (no third-party font CDN).

## Conventions
- Vanilla JS in an IIFE with `"use strict"`, `const`/arrow functions, double quotes and semicolons. Keep dependencies at zero and the build step nonexistent.
- There is only one commit so far ("Karasu stream widget: OBS overlay and link builder"). Use short, imperative or descriptive subjects.
- Testing: there is no automated suite, so verify by hand in a browser. Cover `demo=1`, both layouts, `stats=1`, `avatar=0`, scale and background extremes, an invalid or unknown ID, offline/429 behavior (data kept, then marked stale), the builder copy and simulate buttons, and an OBS browser source if one is available. Report these checks as manual.

## Config and secrets
There are none: the repo has no env vars, credentials or keys. It must not contain private IPs, tokens or user data.
