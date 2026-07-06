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
| 1 (riskiest) | `overridebroadway` + `nathanpaynedotcom` |
| 2 | `matchline` + `tadlockpsychiatry` |
| 3 | `device-source-of-truth` + `friends-and-family-billing` |
| 4 (safest) | `device-platform-reporting` + `swipewatch` |

---

## Review entries (newest first)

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
