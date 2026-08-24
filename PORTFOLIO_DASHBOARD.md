# Portfolio Health Dashboard — 2026-08-24

> **Live-safe:** This doc lives in `conquestaisiri/conquestaisiri`. No live app repo (`swiftjob-systems`, `HelpChain`, `Pacifica-AI`) is touched to generate it. Edits here never affect running screens.

## Snapshot

| Repo | Status | Desc | Topics | README | LICENSE | CI | Tests | Risk |
|------|--------|------|--------|--------|---------|----|-------|------|
| **swiftjob-systems** (public) | Active — flagship | ✅ | ✅ 11 | ✅ 9065b (frozen) | ✅ MIT | 🟡 failing (Setup Node) | 0 | — |
| **HelpChain** (public) | Prototype — canonical | ✅ | ✅ 8 | ✅ 6277b story | ✅ MIT | 🟡 Pages only | 0 | `src` vs `client/src` dupe |
| **Pacifica-AI** (public, `master`) | Prototype | ✅ | ✅ 6 | ✅ 7618b technical | ✅ MIT | 🔴 none | 0 | `master` vs `main` |
| calls-experts-objection-handler | Experiment | ✅ | ✅ 5 | ✅ | ✅ MIT | 🔴 none | 0 | — |
| boujet-your-smart-marketplace (private) | Experiment | ✅ | ✅ 5 | 🔴 none | 🔴 none | 🔴 none | 0 | `.env` history leak (fixed HEAD, purge optional) |
| crypto-companion-bot (private) | Experiment | ✅ | ✅ 6 | 🟡 TODO 11w | 🔴 none | 🔴 none | 0 | 3 lockfiles |
| HELPCHAIN- | Archived | ✅ | ✅ 2 | ✅ | — | — | — | — |
| Upgrade-...-DELIBERATION-ENGINE | Archived private | ✅ | ✅ 3 | — | — | — | — | long name |
| myhelpchain/global | Duplicate — mark archived | README added | — | ✅ | — | — | — | needs owner to Archive toggle |
| myhelpchain/Helpchain | Duplicate wrapper | README local 403 | — | — | — | — | — | needs owner push |

## What reviewers see now (30s)

1. Profile `conquestaisiri` — name/bio/location + README landing (category-above-projects).
2. Pinned (manual — you pin): swiftjob → HelpChain → Pacifica.
3. Each flagship README: problem → who → flow → screenshot placeholder → real architecture → stack → run → decisions → limitations → roadmap.

## Required manual actions (you, not agent)

- [ ] **Revoke PAT** `ghp_wV3MBD...` → Settings → Developer settings → Tokens → Delete. It still validates (`GET /user` 200) and was in clone URLs.
- [ ] **Rotate Supabase** `nnswztxgjiqlzcptrkcp` anon key → Supabase Dashboard → API → Reset. Publishable key was in `boujet/.env` for 58d (private repo limits exposure but history still has it).
- [ ] **Pin repos:** github.com/conquestaisiri → Customize pinned → drag swiftjob, HelpChain, Pacifica (leave 4th empty).
- [ ] **Archive via owner:** Log into `myhelpchain` → `global` → Settings → Archive repository; same for `Helpchain` (push README first — token lacked `admin`).
- [ ] **Screenshots:** Follow `SCREENSHOT_SPEC.md` — capture 1–3 PNG + 1 GIF per flagship from live URLs, compress, add to `assets/` on a **branch** for review (I will not push to live `main` without your approval).

## Live safety contract

- No `src/`, `lib/`, `artifacts/`, `workers-api/`, `supabase/functions`, `wrangler.toml`, `vite.config`, `package.json` edits without a dedicated `docs/portfolio-*` branch + your approval.
- `swiftjob-systems` is **fully frozen** per your lock — zero touches for any reason.
- `HelpChain`/`Pacifica-AI` are live — docs READMEs done; any further change will be proposed as a diff, not auto-pushed.

## CI/Tests audit (2026-08-24, read-only)

- swiftjob `ci-cd.yml` — 5 recent runs `conclusion=failure` at **Setup Node** (not our docs). Likely `actions/setup-node@v4` + `cache: pnpm` vs Node 24/pnpm 11 mismatch. Do not fix on `main` — open `fix/ci-setup-node` branch first.
- HelpChain — workflow `pages-build-deployment` only; no lint/build CI.
- Pacifica — 0 workflows, 0 `*.test.*` in all 3 flagships.

**Next (branch-only):** Add `vitest` for `workspaceStore` (Pacifica) + edge function signature test (HelpChain paystack-webhook) — propose, don''t push.

## History

- Phase 1: Discovered 11 logical repos (2 already deleted pre-audit), classified, fixed `.env`/`dist`/`extracted`, added 8 descs/topics, 4 READMEs, 4 LICENSEs, 2 archives.
- Phase 2: Deep flagship READMEs with real architecture (verified `lib/api-spec/openapi.yaml:1`, `supabase/config.toml:1`, `replit.md:12`), profile positioning `practical AI systems`, screenshot spec, dashboard.

---
*Generated without touching live `main`/`master` code. Source: `gh audit clones` + `GET /user/repos`.*