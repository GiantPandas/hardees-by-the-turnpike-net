# Hardees By The Turnpike Net 🍔🛣️

The **draum-net port** of [Hardee's by the Turnpike](https://giantpandas.github.io/hardees-by-the-turnpike/)
— the synthwave neon-highway driving game — served as its own static GitHub Pages site.

**▶ Live:** <https://giantpandas.github.io/hardees-by-the-turnpike-net/>

Click **START ENGINE** (that click also unlocks the soundtrack — the two ogg remixes are the game).
Steer ◀ ▶ / A·D, gas ▲ / W, brake ▼ / S. Grab ⛽ gas cans, chain ☕ coffee for top speed, squeeze
past trucks for near-miss surges. At 5.6 miles, Hardee's is between here and Cleveland.

## What this repo is

A **deploy mirror**: it carries the game (`games/turnpike/`), the vendored draum runtime
(`vendor/engine/`) and the zero-dependency static-site builder (`scripts/build-static.mjs`) so the
site builds and deploys from here alone — no install step, no server, like every game page in the
stable.

The **source of truth** is [`GiantPandas/draum-net`](https://github.com/GiantPandas/draum-net) at
`games/turnpike/`, where the game is developed, gated (draum check + 8 playtests + unit suite) and
studied live. To update this site: re-copy `games/turnpike/` (and `vendor/engine/` if the runtime
moved) from draum-net, commit, push — CI rebuilds and redeploys.

## Run it locally

```bash
npm run play     # builds dist-site/ and serves it (any static server works)
```

Built by hand: `GAME=turnpike SITE_TITLE="Hardees By The Turnpike Net" node scripts/build-static.mjs`
— the site lands in `dist-site/`, servable from any web server.

## Deploy

`main` → `.github/workflows/pages.yml` → build + GitHub Pages. One game per site; this repo is the
turnpike's own page, independent of the draum-net studio site.