# Flucto Landing — State / Handoff

State: **READY TO DEPLOY** — branch `feat/creator-demo-homepage`: AI-video-creator homepage redesign (12-clip demo gallery under `public/demos/`, four-installer section, honest-limits FAQ, docs updated to v1.18 / 12 sites / cli-setup.zip bootstrap). Verified with `npm run lint`, `npm run build`, and browser QA of all 12 posters plus English/Korean docs; push to `main` deploys.

## Context
- Branch: `main`
- Live: `https://flucto.ponslink.com`
- Repo: `DeclanJeon/flucto-landing` (GitHub) — push to `main` auto-deploys

## What's finished (2026-08-29)

1. **History router** — `#/docs` hash replaced with path-based `/docs` (`pushState` + `popstate`). In-app links navigate client-side; direct hits are served as real static pages.
2. **SSG migration** — `vite-react-ssg` + `react-router-dom` v6. Four pages prerendered at build time:
   - `/` (en home) → `dist/index.html`
   - `/ko` (ko home) → `dist/ko/index.html`
   - `/docs` (en docs) → `dist/docs/index.html`
   - `/ko/docs` (ko docs) → `dist/ko/docs/index.html`
3. **Per-route, per-language SEO** — `<html lang>`, `<title>`, description, canonical, `og:*` baked into each HTML via the `<Head>` component. No client-side meta swap.
4. **`?i18n=1` toggle guard** — the KO/EN button is hidden in production; append `?i18n=1` to reveal it for QA.
5. **First-paint fix** — `scripts/postbuild.mjs` injects `<link rel="stylesheet">` into every prerendered HTML (vite-react-ssg otherwise ships CSS only via the JS bundle → unstyled skeleton flash on first paint).
6. **Deploy hardening** (`.github/workflows/deploy.yml`):
   - `sudo -n` on every sudo, `ssh -n` on every ssh (fail fast, no hangs)
   - wipe remote dist before scp (stale-file shadowing)
   - `touch` every file after scp (fresh mtime defeats nginx `open_file_cache`)
   - `sudo -n nginx -s reload`
   - build-stamp comment in every HTML → `curl -s https://flucto.ponslink.com/ | grep build-stamp` shows which build is live
7. **README** — rewritten to document routes, i18n behavior, postbuild, deploy pipeline.

## What's finished (2026-12-01)

1. **`/version.json` no longer goes stale in the UI** — the zone caches every GET for 1h at
   the edge (`cache_level=aggressive`, edge TTL 3600) and ignores the origin's `no-store`, so
   the landing kept reporting the previous release (showed 1.25.2 after the v1.26.0 deploy
   while the origin already served 1.26.0).
   - `src/App.tsx` now fetches `/version.json?t=<Date.now()>` with `cache: 'no-store'` — a
     unique query string is a distinct cache key, so it always reaches the origin. Verified
     live: bundle `app-s8aP4oQB.js` carries the buster and the page shows 1.26.0.
   - CI verification curls `/version.json?cb=$(date +%s)` for the same reason.
   - **Zone cache rules do not work on this zone** — two candidate rules (bypass
     `/version.json`, 60s HTML TTL) were accepted by the API (ruleset versions 2–6) yet the
     edge kept answering `cf-cache-status: HIT` with `age` past the configured TTL, for both
     the bare path and a fixed query string. Reverted to the original single rule (ruleset
     version 7) so the zone is exactly as it was. Evidence run 2026-12-01.
2. **CRLF churn stopped** — added `.gitattributes` (`* text=auto eol=lf` + binary list). An
   editor saving CRLF used to report all 24 files as modified (5.2k lines of whitespace-only
   diff, `git diff -w` empty); the working tree is clean again.

## What's finished (2026-12-01, later)

**The limitations section no longer disappears.** `framer-motion`'s `initial` state
(`opacity:0; transform:translateY(28px)`) is baked into the prerendered HTML for the seven
"honest edges" cards. A visitor whose system asks for reduced motion gets `initial` dropped
client-side — but React leaves the server's inline style in place, so the cards stayed at
opacity 0 forever and the section looked empty. Confirmed by loading the live page in a
reduced-motion browser: all seven cards computed `opacity: 0` while sitting in the viewport.

Fix = `src/index.css`: `.reveal-safe .card` is forced to `opacity:1; transform:none` under
`@media (prefers-reduced-motion: reduce)` and `@media (scripting: none)`; the grid in
`src/App.tsx` now carries the `reveal-safe` class. Verified both paths in Chrome — reduced
motion: 7/7 visible; normal motion in a visible tab: 0 → 1 on scroll (the seventh card,
below the fold, still waits for its own entrance).

Note for future QA: IntersectionObserver never fires in a hidden/headless tab
(`document.visibilityState === "hidden"`), so `whileInView` animations cannot be verified
there — use a headed window (`BROWSER_AGENT_HOME=/tmp/ba-headed CHROME_HEADLESS=0 agbrowse
start --port 9225`) or you will "reproduce" a bug that does not exist.

## How to resume

## How to resume
```bash
cd ~/Documents/Projects/Products/01_Persnal_Work/flucto-landing
NODE_ENV=development npm ci     # NOTE: NODE_ENV=production is set in this shell env; npm skips devDependencies without this
npm run dev           # localhost:5173
npm run build         # SSG build + postbuild (stylesheet link, stamp, flat mirrors)
npm run lint
git add -A && git commit -m "msg"
git push              # → CI auto-deploys to flucto.ponslink.com
```

## Gotchas
- **`NODE_ENV=production` is exported in the local shell** — plain `npm install` / `npm ci` silently skips devDependencies (vite, tailwind, typescript...) and the build fails with confusing ENOENT errors. Always prefix with `NODE_ENV=development`.
- **Cloudflare caches every GET for 1h at the edge** (`cache_level=aggressive`). `/version.json`
  avoids this because the app and CI append a unique query string; a bare
  `curl https://flucto.ponslink.com/version.json` can still print the previous release until
  the edge TTL expires — that is the cache, not a failed deploy.
- **HTML is also edge-cached for 1h and the purge step has never run**: `CF_ZONE_ID` /
  `CF_API_TOKEN` are not repo secrets (confirmed in run 46522958765 and 46529099689 —
  "skipping purge"). So a deploy can serve the previous HTML for up to an hour unless you
  purge by hand (`cf cache purge -z ponslink.com --body '{"hosts":["flucto.ponslink.com"]}'`).
  Verify a deploy with a cache-buster:
  `curl -s "https://flucto.ponslink.com/?nocache=$(date +%s)" | grep build-stamp`.
- **nginx on the origin** was also observed serving stale fds after scp in one deploy; the deploy step already defends (wipe before scp, `touch` after scp, `sudo -n nginx -s reload`).
- Live sanity check: `curl -s 'https://flucto.ponslink.com/?nocache=1' | grep build-stamp` and `/version.json`'s `builtAt` should both be from the latest deploy.
- If the host's nginx config ever gains `try_files ... $uri.html`, the flat mirrors in `dist/` are already in place.

## Not done / possible next
- **Add `CF_ZONE_ID` + `CF_API_TOKEN` repo secrets** (token needs Zone.Cache Purge on
  `ponslink.com`). This is the only thing that makes a deploy visible immediately instead of
  up to an hour later, and the purge step in `deploy.yml` is already written for it.
- SEO/SSR is done for the four pages; if more routes are added, add them to `src/main.tsx` routes + `scripts/postbuild.mjs` targets + README table.
- The `flucto` product repo still has an operational task pending: NPM_TOKEN secret verification for the npm publish pipeline (see `flucto/docs/work-orders-2026-08.md`).
