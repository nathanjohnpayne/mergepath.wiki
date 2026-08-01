# Propagation wave order — monthly review log

> **Canonical policy lives in-repo, not here.** The authoritative wave-order table and change-handling procedure are [`docs/agents/propagation-ordering.md`](https://github.com/nathanjohnpayne/mergepath/blob/main/docs/agents/propagation-ordering.md) (`Status: canonical, in-repo source of truth`, enforced by the `md-prose-wrap` gate). This wiki page is **only the dated monthly review log** — the running record of each month's risk-signal re-measurement and the decision it produced. It replaces the tracker role that GitHub issue [#492](https://github.com/nathanjohnpayne/mergepath/issues/492) used to serve, so that role no longer needs an always-open issue. The complete verbatim record of #492 (original body + all comments) is preserved on the [Propagation-Wave-Order-Review-Log-Archive](Propagation-Wave-Order-Review-Log-Archive) page.

## How this log is maintained

The local Claude Code scheduled task `propagation-order-monthly-review` runs at 09:00 on the 1st of each month. Each run re-measures per-consumer risk signals — config divergence (overrides / unique `facts`), churn (recent PR/line volume), recent propagation failures, framework/visibility changes — and then either:

- **No change** → append a `No change — order holds (YYYY-MM-DD)` entry below.
- **Material change** → append an entry with a one-line changelog **and** open a PR re-syncing the order table in the canonical doc, so the doc never lags the review.

The order is a **soft heuristic** — only shift it on a real, defensible signal; don't churn it cosmetically.

## Current order snapshot (for reference only — canonical doc wins)

| Wave | Pair |
|---|---|
| 0 (newly enrolled) | `gaycruisebingo` (single) |
| 1 (riskiest) | `overridebroadway` + `nathanpaynedotcom` |
| 2 | `matchline` + `tadlockpsychiatry` |
| 3 | `device-source-of-truth` + `friends-and-family-billing` |
| 4 (safest) | `device-platform-reporting` + `swipewatch` |

---

## Review entries (newest first)

### 2026-08 (August) — No change — order holds

Re-measured the risk signals across all **9** consumers. The riskiest-first ordering and all four steady-state pairings still reflect them; `gaycruisebingo` stays in wave 0. No canonical-doc change, so `docs/agents/propagation-ordering.md` was not touched.

**Snapshot-table drift corrected (this page only).** The snapshot above was missing the wave-0 (`gaycruisebingo`) row that the canonical doc has carried since #741. The doc is truth and was already correct; the stale copy was here. Added the row so the reference table matches. This is a correction to the log's own snapshot, not an order change.

**Config divergence — manifest surface (`sync-to-downstream.sh --audit`, hub `d70f3be`).** Uniform. Every consumer reports the same profile — 11 paths drifted, 2 missing, 96 in sync — with one exception: `friends-and-family-billing` reports 10/3 because `docs/agents/code-review-requirements.md` is *missing* there rather than drifted (the known #780 gap, which the next wave closes now that the doc is a canonical `paths:` entry). The drifted set is identical everywhere (`codex-p1-gate.sh`, `merge-clearance-gate.sh`, their two paired tests, `agent-review.yml`, `repo_lint.yml`, `scripts/ci/`, `scripts/workflow/`, three `docs/agents/` files), and `tests/test_git_identity_hygiene.sh` + `docs/agents/prose-line-wrapping.md` are missing fleet-wide. That is a **uniform payload gap** — the fleet is simply behind hub HEAD since the `5efdf3d` wave of 2026-07-29 — not per-consumer idiosyncrasy, so it does not move the relative ranking. Same reasoning as the #455 finding in the July entry.

**Config divergence — off-manifest (the axis that actually ranks):**

- **`nathanpaynedotcom`** — still the sole carrier of `tools.eslint.enabled: false` (its `.coderabbit.yml`, the #426 Astro-parser workaround), and the largest `.coderabbit.yml` among the steady-state consumers (81 lines, 5 `path_instructions`). Only Astro consumer. **Wave 1 holds.**
- **`overridebroadway`** — **new signal, and a stronger one than the historical rationale.** It is a Next.js app (`next` in dependencies, `eslint-config-next` in devDependencies) still carrying the `create-next-app` `eslint.config.mjs` from its 2026-02-18 initial commit. The manifest-delivered CJS `eslint.config.js` now **shadows** it under ESLint v9 flat-config resolution (`.js` resolves before `.mjs`, and `package.json` declares no `"type"`), so its Next core-web-vitals + TypeScript rules are installed but never enforced. Its manifest `facts:` (`frameworks: [react, typescript]`) do not record Next either. 5 bespoke `path_instructions`. **Wave 1 holds** — now on a live signal rather than the spent "CodeRabbit-disabled era" one. Worth a follow-up issue (this review does not open one — it is scoped to the wave order, and this is a consumer-config question, not an ordering one).
- **`matchline`** — sole carrier of the `.github/workflows/repo_lint_local.yml` annex (1328 bytes). Real per-consumer wiring, but **contained by construction**: the annex is never propagated, so it cannot be clobbered — which is exactly what #655 built it for. Fewest `path_instructions` in the fleet (2, tied with `tadlockpsychiatry`) and the deepest bot history. **Wave 2 holds.**
- **`friends-and-family-billing`** — divergence still entirely template-folded (`testing: vitest`, `jsx_in_js: true`); the only un-folded item is the missing `code-review-requirements.md` above, which the next wave closes on its own. July's entry named it the first candidate to promote toward Wave 2 "if it ever gains an un-folded or bespoke override" — it has not. **Wave 3 holds.**
- **`gaycruisebingo`** — sole carrier of hub-only bootstrap residue: 6 files (`docs/agents/{coderabbit-audit,propagation-ordering,templated-propagation,bootstrap-runbook}.md`, `tests/test_repo_lint_consumer_safety.sh`, `scripts/bootstrap/template-mirror.sh`) plus a `.coderabbit.yml` **byte-identical to the hub's**. All 8 other consumers carry **zero** of these. The sync engine and manifest are correctly absent.
- `device-source-of-truth`, `device-platform-reporting`, `swipewatch`, `tadlockpsychiatry` — nothing new; `exclusions:` in `.mergepath-sync.yml` is still `[]` fleet-wide.

**Churn (2026-07-01 → 2026-08-01, locally-authored PRs only — `mergepath-sync/` branches excluded so the propagated payload does not inflate the signal):** gaycruisebingo 275 PRs / +138,990 −19,651; matchline 52 / +9,595 −3,129; nathanpaynedotcom 23 / +2,117 −1,675; friends-and-family-billing 20 / +866 −861; overridebroadway 16 / +2,901 −2,351; device-source-of-truth 16 / +1,957 −879; tadlockpsychiatry 12 / +1,172 −764; device-platform-reporting 11 / +687 −929; swipewatch 2 / +19 −19.

**Churn read.** The W1/W2 churn ranks inverted this month — matchline (52) is now roughly double nathanpaynedotcom (23), where July had nathanpaynedotcom at 104 and matchline at 32. That is *not* enough to promote matchline. Churn is the secondary axis; the doc's stated dominant failure mode is per-consumer idiosyncrasy, and on that axis matchline is the least divergent of the three (2 `path_instructions`, its one local override structurally contained by the annex) while both Wave 1 repos carry unique, live config overrides. A single month of inverted churn between adjacent waves is the kind of signal the "don't churn it cosmetically" rule exists to absorb. Re-examine next month if the inversion persists.

**Recent propagation failures: none per-consumer.** No open `propagation-drift` issues (the last, #458, closed 2026-06-16). Zero `codex-p1-gate` or `merge-clearance-gate` FAILUREs on any sync PR in the window. The 2026-07-28/29 sequence looks alarming in raw PR counts and is not: swipewatch absorbed a 7-round canary chain (#87–#93) before the fan-out, then the `d651370` fan-out was closed across all 8 steady-state consumers and re-cut as `5efdf3d`, which merged everywhere. Both are the documented fix-at-source / `--recreate-existing` procedure working, and the swipewatch chain is the canary role — which is selected separately from the fan-out order, so it is not an argument to promote a Wave 4 repo. The only red checks on the closed PRs were `Label Gate` (also red on the merged #94, so non-blocking) and one `auto-merge-on-approval` post-removal flake.

**Framework / visibility.** All 9 consumers remain public; visibility still does not distinguish the tiers. One framework delta vs the table's assumptions: `overridebroadway` is Next.js (above). No other stack changed.

**Why `gaycruisebingo` stays in wave 0.** Its manifest-surface backlog *is* reconciled — first sync PR (#512) merged 2026-07-29, and its drift profile is now identical to the steady-state fleet (11/2/96). But the doc's exit condition is two-part ("once its backlog is synced **and** it settles into the steady-state ranking"), and neither remaining half is met. It is the only consumer carrying hub-only bootstrap residue, and that residue is **invisible to the manifest audit** — those paths are not on manifest surface, so a clean audit is not evidence of no divergence. And 275 locally-authored PRs / +139k lines in one month is roughly 5× the next-highest consumer; that is not a settled repo. Both halves should be re-checked next month.

**Doc-accuracy note (not an order change).** The canonical doc's wave-0 cell is written in the pre-first-sync tense ("Until its first sync reconciles that drift…", "its first wave PR must be read carefully for real local modifications vs missed upstream fixes"). That framing is now spent — the first sync landed clean. The *ranking* is unchanged, so per the maintenance rule this review did not open a doc PR; recording it here so next month's review can retire or rewrite that rationale if gaycruisebingo is still in wave 0.

### 2026-07 (July) — No change — order holds

Re-measured the risk signals; the riskiest-first pairing still reflects them.

**Churn (PRs created since 2026-06-01):** nathanpaynedotcom 104 (W1), friends-and-family-billing 61 (W3), matchline 32 (W2), overridebroadway 25 (W1), device-source-of-truth 25 (W3), device-platform-reporting 24 (W4), tadlockpsychiatry 23 (W2), swipewatch 17 (W4).

**Config divergence (from `.mergepath-sync.yml` facts):**

- **overridebroadway** — only CJS + TypeScript consumer; most historical special-casing. Wave 1.
- **nathanpaynedotcom** — only Astro consumer; carries the eslint-disabled override; highest churn. Wave 1.
- **friends-and-family-billing** — most template-folded facts (`testing: vitest`, `jsx_in_js: true`). Wave 3.
- **device-platform-reporting** — only Jest consumer (`testing: jest`, `jsx_in_js: true`). Wave 4.
- **swipewatch** — `frameworks: []` (JS baseline only); documented ESLint canary. Wave 4.
- **matchline / tadlockpsychiatry / device-source-of-truth** — react(+typescript), no unusual facts.

**Recent propagation failures:** the then-open #455 drift audit showed the consumers uniformly behind on the same canonical files — a uniform payload gap, not a per-consumer idiosyncrasy, so it did not shift the relative ranking. (That wave has since landed: all 8 consumers were brought current to hub `fd103f8` and #455 closed clean on 2026-07-06.)

**Notes:** nathanpaynedotcom churn (104) reaffirms Wave 1 even more strongly. friends-and-family-billing is the clear 2nd-highest churn (61) and carries the most template-folded divergence; it stays in Wave 3 (public, divergence already absorbed into the template) but is the first candidate to promote toward Wave 2 if it ever gains an un-folded or bespoke override. Order table unchanged.

### 2026-06 (June) — Monthly review automation went live

Local Claude Code scheduled task `propagation-order-monthly-review` established, running at 09:00 local on the 1st of each month. Each run re-measures the per-consumer risk signals and either edits the canonical order table with a one-line changelog or records `no change — order holds`. Caveat: it runs while the Claude Code app is open (or catches up on next launch), so a review may land a little after the 1st if the app was closed.
