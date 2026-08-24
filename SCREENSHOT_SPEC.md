# Screenshot & Demo Spec — Flagship Projects

## Why

Portfolio reviewers decide in 30 seconds. README without visuals = missed opportunity. Each flagship needs 1–3 PNG + 1 GIF that story-load before install.

## SwiftJob — Global Workforce Platform

**Required:**
- `assets/screenshots/01-careers.png` — job grid (14 jobs, filters, search, pagination)
- `assets/screenshots/02-apply.png` — 19-field form + R2 resume upload (drag-drop, 10MB limit)
- `assets/screenshots/03-admin.png` — admin table (paginated, status dropdown New→Hired, detail modal)

**GIF (30s):** `assets/demo/swiftjob.gif` — landing → apply → admin changes status → applicant email arrives.

**How to capture:** `pnpm --filter @workspace/swiftjob-systems dev` (5173) + `workers-api` dev; use Chrome 1280×800, hide devtools, crop to content. No fake data — use real seed jobs.

## HelpChain — Task Marketplace

**Required:**
- `01-home.png` — hero + category grid (green #0C6B38)
- `02-task.png` — create-request form + discover list with offers
- `03-escrow.png` — wallet (deposit via Paystack → hold → release)

**GIF:** `helpchain.gif` — home → create-request → discover → request-details → wallet deposit → confirm completion → release.

**How:** `npm run dev` (5000), Supabase project `ravrqyznbypvgotjdhev`, Paystack test key.

## Pacifica-AI — Trading Terminal

**Required:**
- `01-terminal.png` — full 12-col grid (chart colSpan 12, orderbook 5 + trades 7)
- `02-copilot.png` — copilot sidebar + AI summary widget
- `03-widgets.png` — watchlist + market stats

**GIF:** `pacifica.gif` — switch symbol/timeframe → widgets re-render, toggle widget visibility via store.

**How:** `pnpm --filter @workspace/pacifica-terminal dev` → `/app`, mock data already static.

## Technical requirements

- PNG, 1200–1600px wide, ~200–400KB (compress with `tinypng` or `oxipng`)
- GIF ≤5MB, 10fps, 800px wide (use `ScreenToGif` or `ffmpeg -vf scale=800:-1`)
- Store in `assets/screenshots/` + `assets/demo/`, reference in README with relative path `![careers](assets/screenshots/01-careers.png)`
- Never commit `dist/` or `.mp4` — GIF only for README

## Implementation order

1. Deploy Workers/frontend so screenshots are of production URL (not localhost).
2. Capture, compress, add to repo, update README `Screenshot / Demo` section (already has placeholders).
3. CI check: `vite build` must still pass after adding assets (assets are static, not imported).

## Tests & CI audit (2026-08-24)

- swiftjob: CI exists (`ci-cd.yml`) but 5 recent runs `failure` — inspect `typecheck` job (likely missing `DATABASE_URL` env or pnpm cache). No tests (0 *.test.* files).
- HelpChain: `pages-build-deployment` only (GitHub Pages). No CI for lint/build, 0 tests.
- Pacifica: 0 workflows, 0 tests.

**Recommendation (Phase 2.5):** Do not add CI tests yet — fix failing swiftjob CI first, then add `vitest` for HelpChain edge functions and Pacifica `workspaceStore`.