# Karasu stream widget

An OBS browser source that shows a Karasu player's stats live on stream, in
karasu.live's look: ELO and level with progress to the next one, leaderboard
rank, today's matches, won/lost, ELO and K/D today, and the last five results.
When a match ends, it counts the ELO up or down to the new value, floats the
change off the number and slides the new result in.

Hosted at **https://widget.karasu.live**. That page builds a player's widget
link and offers a live preview and a button that plays a sample win or loss.

## How it works

The site is plain static HTML, CSS and JavaScript in `public/`. There is no
build step, no package manager and no server code.

| File | Role |
|------|------|
| `public/overlay.html` + `assets/widget.js` / `widget.css` | The widget that OBS loads (served as `/overlay`). |
| `public/index.html` + `assets/builder.js` / `builder.css` | The link builder with a live preview iframe. |
| `public/assets/fonts/` | Quantico and Oxanium (OFL), served locally. |
| `public/assets/karasu-mark.png`, `stardust.svg`, `favicon.png` | Brand assets. |
| `deploy/deploy.sh`, `deploy/nginx.conf` | Publish script and Nginx vhost. |

- **Data source:** the widget reads the [Karasu public API](https://karasu.live/developers),
  `GET https://api.karasu.live/public/v1/players/{steamId}`, directly from the
  browser source. CORS is open (`Access-Control-Allow-Origin: *`) and the limit
  is 10 requests a minute per IP, so there is no server-side proxy and one
  streamer can never use up another's limit. The endpoint is implemented in
  `karasu-v2-api` (`src/public-api/`).
- **Polling:** every 45 s plus up to 4 s of random jitter. After a 429, a
  400/404 or a network error, it waits 90 s before the next request. The last
  good numbers stay on screen. They are marked stale after 4 minutes without a
  successful response. Before the first successful load, the widget shows
  "Player not found" or "Karasu is unreachable".
- **Builder:** it accepts a karasu.live profile link or a 17-digit Steam ID,
  fetches the player **once**, and passes the data to the preview iframe
  (`/overlay?...&preview=1`) with same-origin `postMessage` (`kw:ready`,
  `kw:data`, `kw:simulate`). Because of that, changing options never spends
  API quota. **Copy** produces `https://widget.karasu.live/overlay?id=…&…`.
- **Levels:** the progress bar uses Karasu's ladder: ten 400-point levels, then
  Ultimate from 4500. These values are copied from `utils/eloTier.ts` in the
  web app; keep them in sync.

### "Today"

The API returns only the last five matches. The widget keeps its own per-day
tally in the browser source's `localStorage` (keys `kw:v1:<steamId>:…`; older
days are pruned) and adds today's matches on every poll. Whenever the day's
first match is still among those five, it also pins the day's starting ELO, so
"ELO today" stays exact past five games. If the widget is first opened after
more than five games that day, the match count shows as a lower bound (`5+`).
The day rolls over at local midnight, or at the hour set with `daystart`.
Preview and demo modes keep everything in memory and persist nothing.

## Widget link parameters

| Parameter  | Values                    | Default |
|------------|---------------------------|---------|
| `id`       | 17-digit Steam ID (the first 17-digit run in the value is used) | required unless `demo=1` |
| `layout`   | `card`, `bar`             | `card`  |
| `stats`    | `1` adds the last-20 row (K/D, ADR, HS, win rate; card only) | off |
| `avatar`   | `0` hides the Steam avatar | shown  |
| `daystart` | hour `0`–`23`             | `0`     |
| `scale`    | `0.5`–`3`                 | `1`     |
| `bg`       | panel opacity `0`–`100`   | `90`    |
| `demo`     | `1` shows sample data     | off     |
| `preview`  | `1` is used internally by the builder iframe: data comes from the parent page, nothing is persisted, and simulated results are allowed | off |

Out-of-range numbers are clamped.

## Local development

```bash
cd public && python3 -m http.server 8080
```

Open `http://localhost:8080/overlay.html?demo=1` or `http://localhost:8080/`.
The builder's preview loads `/overlay`, which Nginx maps to `overlay.html`
(`try_files $uri $uri.html`). `python3 -m http.server` doesn't do that mapping,
so the preview frame there returns 404. Use a server that maps extensionless
paths, or test the widget directly at `overlay.html`. Data with a real `id`
comes from the production public API and counts against your IP's limit.

There are no automated tests or CI. Check changes by hand in a browser, and in
an OBS browser source if possible, covering both layouts, `demo=1`, an unknown
ID, and scale/background extremes.

## Deploy

```bash
./deploy/deploy.sh
```

Run it on the web host. It uses `rsync -a --delete` to copy `public/` into
`/www/wwwroot/widget.karasu.live`, excluding `.well-known/` so certbot's
challenge directory survives, then tries to `chown` the files to `www`. The
Nginx vhost is `deploy/nginx.conf`, installed at
`/www/server/panel/vhost/nginx/widget.karasu.live.conf`. The site is behind
Cloudflare in Full (strict) mode with a Let's Encrypt certificate that certbot
issues through the webroot challenge (port 80 serves only
`/.well-known/acme-challenge/` and redirects everything else).

Caching: HTML is `no-cache`, so a fix reaches every OBS on its next load.
`/assets/` is cached for 1 hour, and fonts are immutable for a year. Asset URLs
carry `?v=N`. **Bump `v` in `overlay.html` / `index.html` whenever you change
`widget.*` or `builder.*`.** Deploying changes the overlay for every streamer
on their next reload.

## Credits

Quantico and Oxanium are licensed under the SIL Open Font License
(`public/assets/fonts/*-OFL.txt`). The Karasu name and mark belong to
Karasu.
