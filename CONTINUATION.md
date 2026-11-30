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

1. **`/version.json` no longer goes stale** — the zone caches every GET for 1h at the edge
   and ignored the origin's `no-store`, so the landing kept reporting the previous release
   (showed 1.25.2 after the 1.26.0 deploy). Two fixes:
   - `src/App.tsx` fetches `/version.json?t=<Date.now()>` with `cache: 'no-store'` — a unique
     query is a distinct cache key, so it always reaches the origin.
   - Zone cache rule (id `410edacdd5f047ac886cb25d8a20c12c`, zone `ponslink.com`,
     phase `http_request_cache_settings`): bypass cache for
     `http.host eq "flucto.ponslink.com" and http.request.uri.path eq "/version.json"`.
     Backup of the ruleset before the change: `/tmp/cf-backup/ponlink-cache-rules-before.json`.
2. **CRLF churn stopped** — `.gitattributes` (`* text=auto eol=lf`, binary list) so an editor
   saving CRLF no longer reports all 24 files as modified.
3. **CI verification** now curls `/version.json?cb=$(date +%s)`; the bare URL could print the
   previous release and look like a failed deploy.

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
- **Cloudflare caches every GET for 1h** (zone rule on `ponslink.com`). `/version.json` got its
  own bypass rule on 2026-12-01, but HTML pages still rely on the purge step in deploy.yml —
  and that step **has never run**: `CF_ZONE_ID` / `CF_API_TOKEN` are not set as repo secrets
  (confirmed in run 46522958765: "skipping purge"). Until they exist, a deploy can serve the
  previous HTML for up to an hour. Verify with a cache-buster:
  `curl -s "https://flucto.ponslink.com/?nocache=$(date +%s)" | grep build-stamp`.
- **nginx on the origin** was also observed serving stale fds after scp in one deploy; the deploy step already defends (wipe before scp, `touch` after scp, `sudo -n nginx -s reload`).
- Live sanity check: `curl -s 'https://flucto.ponslink.com/?nocache=1' | grep build-stamp` and `/version.json`'s `builtAt` should both be from the latest deploy.
- If the host's nginx config ever gains `try_files ... $uri.html`, the flat mirrors in `dist/` are already in place.

## Not done / possible next
- SEO/SSR is done for the four pages; if more routes are added, add them to `src/main.tsx` routes + `scripts/postbuild.mjs` targets + README table.
- The `flucto` product repo still has an operational task pending: NPM_TOKEN secret verification for the npm publish pipeline (see `flucto/docs/work-orders-2026-08.md`).
