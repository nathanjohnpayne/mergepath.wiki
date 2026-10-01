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
| 0 (riskiest — re-based 2026-09-01) | `fiveacross` (single) |
| 1 (riskiest of the steady state) | `overridebroadway` + `nathanpaynedotcom` |
| 2 | `matchline` + `tadlockpsychiatry` |
| 3 | `friends-and-family-billing` (single) |
| 4 (safest) | `swipewatch` (single) |

*Snapshot corrected 2026-10-01 (this page only, no order change): wave 3 still listed `device-source-of-truth`, dropped as a consumer on 2026-09-05; the canonical doc was already correct. Earlier correction, 2026-09-01: it had carried the pre-rename `gaycruisebingo` slug (renamed to `fiveacross` on 2026-08-27) and still listed `device-platform-reporting` in wave 4, though that repo was archived and dropped as a consumer on 2026-08-26. The canonical doc was already correct on both; the stale copy was here.*

---

## Review entries (newest first)

### 2026-10 (October) — Order holds — fiveacross wave-0 rationale corrected (doc PR #1557, merged)

> Canonical doc re-synced by [#1557](https://github.com/nathanjohnpayne/mergepath/pull/1557), merged 2026-10-01 as `5d8e395`: every row re-dated 2026-10-01 and the fiveacross CodeRabbit-disabled claims retired. No repo changes position. Ten Codex rounds; the late rounds all targeted a canary-leg procedure added during review, which was then cut back to the measured fact. Observed evidence that CodeRabbit is actually reviewing fiveacross again: 20 of its 40 most recent PRs carry a `coderabbitai` review, the newest on 2026-09-30.

**Consumer set — the manifest wins over the task file.** `.mergepath-sync.yml` at `origin/main` lists **7** consumers: matchline, nathanpaynedotcom, overridebroadway, friends-and-family-billing, swipewatch, tadlockpsychiatry, fiveacross. The scheduled-task file's 2026-09-01 snapshot still names `device-source-of-truth` (8 repos); that repo went dormant and was dropped on 2026-09-05. The canonical doc already said 7; this page's snapshot table still listed it in wave 3 and is corrected above.

**Changelog:** fiveacross#1209 re-enabled CodeRabbit on 2026-09-12 (both paired keys), so the wave-0 bot-posture signal and the "cannot supply the advisory CodeRabbit leg" constraint are spent; wave 0 now holds on churn + residue alone. All five rows re-dated 2026-10-01.

**Churn (2026-09-01 → 2026-10-01, locally-authored PRs only).** Paged GraphQL, coverage verified (oldest fetched PR predates the window on every repo; fiveacross needed 25-per-page after a 502 at 100). Excluded `mergepath-sync/*` **and** the `codex/deliver-1192-*` branches: that hub-payload delivery shipped ~+10,468 lines to six consumers on a non-sync branch and would otherwise inflate every quiet repo by an order of magnitude. fiveacross 154 PRs / +144,960 −15,407; nathanpaynedotcom 107 / +26,143 −5,671; matchline 40 / +19,691 −3,106; overridebroadway 29 / +4,547 −2,540; friends-and-family-billing 23 / +3,592 −1,482; tadlockpsychiatry 14 / +2,544 −1,874; swipewatch 6 / +3,585 −184.

**Churn read.** fiveacross remains far ahead and is now one of only two wave-0 legs. The new fact is **matchline at rank 3** (15 → 40 PRs), above both overridebroadway and every lower tier. Not promoted: its config divergence is unchanged (annex + consumer-only kit files, both contained), and one month of volume against no new idiosyncrasy is the cosmetic churn the rule absorbs. Re-examine next month if it persists — same treatment `device-source-of-truth` got in September.

**Config divergence.**

- **`fiveacross`** — CodeRabbit **re-enabled** 2026-09-12 by fiveacross#1209 (`reviews.auto_review.enabled: true`, `coderabbit.enabled: true`). It also now runs `phase_4b_automation.enabled: true` with a waived round cap, as does nathanpaynedotcom; neither bears on fan-out risk. Residue unchanged: against hub `7f63f98` (554 tracked paths) it holds 456 vs 355–368 elsewhere, and is sole carrier of **90** (same as September). Tree 1,605 files vs next-highest 824. **Wave 0 holds, on churn + residue.**
- **`nathanpaynedotcom`** — `tools.eslint.enabled: false` (#426) still present, sole carrier; only Astro consumer. **Wave 1 holds.**
- **`overridebroadway`** — Next.js shadowing still reproduces: `.mjs` + `.js` both present, no `"type"`, and its `eslint.local.config.js` (unchanged since 2026-08-04) registers `@next/next` but enables none of its rules. Manifest `facts:` still omit Next. **Wave 1 holds.**
- `matchline`, `tadlockpsychiatry`, `friends-and-family-billing`, `swipewatch` — no new overrides. Window edits to `.github/review-policy.yml` were the fleet-uniform "enable current-head external review gate" change; swipewatch's only `.coderabbit.yml` edit retargeted a `path_instructions` path (`app.js` → `public/app.js`). `exclusions:` still `[]` fleet-wide; manifest `facts:` unchanged.

**Kit divergence — still not a ranking axis.** Hub kit is 126 paths at `7f63f98`. Consumer-to-consumer, only wave-lag cohorts differ: nathanpaynedotcom is **ahead** of the fleet (it merged the `eb178a1` sync, 120/126 hub-identical, and is the sole carrier of 6 newer hub paths for that reason — not residue); swipewatch + fiveacross share an intermediate tuple on `check_codex_scripts` and `repo-lint-dependencies.json`; the other four sit at the `a6440f9` revision (109 identical, 16 differing, 1 absent). No local adaptations. Consumer-only extras: matchline 4, fiveacross 1 (`check_synthetic_uptime_parsers`).

**Recent propagation failures — uniform, and the fleet is stalled.** Open drift issue #1203 (opened 2026-09-07, refreshed 2026-09-28) shows the same 53–54 drifted / 4–6 missing paths on **every** consumer: the last fleet-wide wave merged was `a6440f9`. The swipewatch canary was re-cut 11 times between 2026-09-25 and 2026-09-26 (#121–#131), each closed as superseded after Codex P1 findings were fixed at the canonical source (e.g. mergepath#1388, #1425, #1428); #131 at `5ee9434` is still open with failing `Merge clearance gate` / `Codex P1 unresolved threads`. That is fix-at-source working on a uniform payload — it does not move the relative ranking, but the stall is worth an operator look. Other closed sync PRs in the window (nathanpaynedotcom #982, fiveacross #1108/#1109) were superseded by merged re-cuts.

**Tooling defect observed (not fixed here).** #1203's "Per-consumer summary" block misattributes counts: each consumer line reads `in sync 0, drifted 0, missing 0`, with the real counts appended to the following `[sync-to-downstream] cloning …` log line instead. The summary parser is splitting on the wrong line.

**Framework / visibility.** All 7 consumers public; no stack changes. Visibility does not distinguish any tier.

**Measurement hazard, recurred.** Under zsh, an unquoted `?recursive=1` in a `gh api` path is a glob and errors with "no matches found", leaving empty tree files that a later sole-carrier count reads as `0` everywhere — a false clean fleet. Run the measurement under `bash` (or quote the path) and check per-consumer file counts are non-zero first.

**Consumer refs behind this measurement:** matchline `5cd69bd8`, nathanpaynedotcom `1804e41e`, overridebroadway `5027b8af`, friends-and-family-billing `9345c5f2`, swipewatch `898836bf`, tadlockpsychiatry `5eceb92d`, fiveacross `49cea83f`; hub `7f63f98a`.

### 2026-09 (September) — Order holds — table rationales materially re-based (doc PR #1171, merged)

> Canonical doc updated by [#1171](https://github.com/nathanjohnpayne/mergepath/pull/1171), merged 2026-09-01 as `d4326bd`. Five review rounds; the findings and their dispositions are on the PR. One kernel deferred to [#1172](https://github.com/nathanjohnpayne/mergepath/issues/1172).

Re-measured every risk signal across all **8** consumers. **No repo changes position.** The evidence beneath the table did change: one ranking axis is now exhausted, the wave-0 row is re-based onto different signals, and three statements in the canonical doc are falsified by measurement — so this is recorded as a material change and carries a doc PR ([#1171](https://github.com/nathanjohnpayne/mergepath/pull/1171)) rather than a `no change` entry.

**Changelog:** wave-0 `fiveacross` re-based from the spent first-sync/conservatism rationale onto churn + CodeRabbit-disabled posture + bootstrap residue; every row dated 2026-09-01; the "all consumers are public" claim corrected (`device-source-of-truth` went private); `fiveacross` recorded as disqualified from the canary role while CodeRabbit is off there.

**Kit divergence — exhausted, and it no longer ranks anything.** Measured per the canonical § Measuring tier membership procedure against hub `e55fcbc873d15c5d14ee45822058e0df52a2fddf`, where the kit is 124 blobs (75 `100755`, 49 `100644`; up from 115 at 2026-08-20, which is the re-read-at-the-propagating-commit discipline rather than a discrepancy). All eight consumers return the identical hub-relative signature on the full `mode`+`type`+`oid` tuple: **124 byte-identical, 0 differing, 0 absent**. The consumer-to-consumer comparison — the axis a divergence-based tier actually rests on — finds **no path carrying more than one distinct tuple**. The two divergent paths recorded on 2026-08-20 (`check_coderabbit_config`, `check_workflow_parsers`; five distinct tuples between them, with `fiveacross` the sole outlier on both) are reconciled, closed by the `0e203d0` and `2e255194` waves. Clobber risk on this axis is now zero fleet-wide, so kit divergence justifies no tier and cannot pick a canary. Only path-set extras remain, the class a mirror never overwrites: `matchline` 3 consumer-only kit files, `fiveacross` 1 (`check_synthetic_uptime_parsers`). No consumer is missing a hub-shipped kit path.

**Config divergence — measured for the first time as a ranking axis, and it does separate the fleet.** The canonical doc had said this axis "has never been measured for any consumer"; it has now.

- **`fiveacross`** — **new and strong.** Sole consumer with CodeRabbit fully disabled since 2026-08-04, on both paired keys: `reviews.auto_review.enabled: false` in `.coderabbit.yml` *and* `coderabbit.enabled: false` in `.github/review-policy.yml` (the first stops the App reviewing, the second stops the agent waiting). Still the sole carrier of the 6 hub-only bootstrap residue files, unchanged from August and invisible to the manifest audit. Largest tree in the fleet at 1,424 files against a next-highest 753. Its `.sync-overrides.yml` survives but is now **empty** (`version: 1` only) — the `scripts/ci/` skip is gone. **Wave 0 holds, on re-based grounds.**
- **`nathanpaynedotcom`** — still the sole carrier of `tools.eslint.enabled: false` (the #426 Astro-parser workaround), only Astro consumer, 5 `path_instructions`. **Wave 1 holds.**
- **`overridebroadway`** — August's Next.js shadowing signal **still reproduces**: `next` + `eslint-config-next` present, both `eslint.config.js` (manifest CJS) and the `create-next-app` `eslint.config.mjs` on disk, and no `"type"` in `package.json`, so the `.js` shadows the `.mjs` under flat-config resolution and its Next rules are installed but never enforced. Manifest `facts:` still do not record Next. 5 `path_instructions`. **Wave 1 holds.**
- **`matchline`** — annex carrier (`repo_lint_local.yml`) plus 3 consumer-only kit files; both structurally contained. 2 `path_instructions`, tied-lowest. **Wave 2 holds.** Note `fiveacross` now also carries the annex, so matchline is no longer its sole carrier.
- **`device-source-of-truth`** — see visibility below. **Wave 3 holds.**
- `friends-and-family-billing`, `swipewatch`, `tadlockpsychiatry` — nothing new; `exclusions:` in `.mergepath-sync.yml` is still `[]` fleet-wide, and only `fiveacross` carries a `.sync-overrides.yml` at all.

**Churn (2026-08-01 → 2026-09-01, locally-authored PRs only — `mergepath-sync/` branches excluded so the propagated payload does not inflate the signal):** fiveacross 191 PRs / +136,895 −12,577; nathanpaynedotcom 135 / +36,869 −9,599; device-source-of-truth 21 / +7,601 −3,203; overridebroadway 17 / +3,175 −2,641; matchline 15 / +4,447 −2,159; friends-and-family-billing 15 / +2,033 −2,032; tadlockpsychiatry 9 / +1,325 −1,347; swipewatch 0.

**Churn read.** August flagged a matchline/nathanpaynedotcom inversion to re-examine if it persisted. **It did not** — it reverted hard, nathanpaynedotcom 135 against matchline 15, which is the outcome the "don't churn it cosmetically" rule was holding the line for. `fiveacross` is again far and away the highest, and is now the *primary* basis for wave 0 rather than a secondary note. The one genuinely new churn fact is `device-source-of-truth` at rank 3, above both wave-1 repos on volume — not promoted, because its config divergence is nil and a single month of volume against zero idiosyncrasy is exactly the cosmetic churn the rule absorbs. Re-examine next month if the rank persists.

**Framework / visibility — a real change, and the doc was wrong.** `device-source-of-truth` **became private during this window** (verified 2026-09-01: `visibility: private`, and anonymous API access returns 404; cross-checked under both the reviewer and author PATs). It is the fleet's only non-public consumer, and its manifest entry still records `visibility: public` — manifest drift worth a separate follow-up, not fixed here. The canonical doc's rationale paragraph asserted "All 8 consumers are **public** … it no longer distinguishes the tiers"; that sentence is now false and is corrected in #1171. The axis returns only partially: it bears on **canary readability** (the AGENTS.md canary heuristic prefers a public repo so a failure is readable without auth), not on fan-out clobber risk, so it does not move the ranking. No other stack changed; `overridebroadway` remains the unrecorded-Next.js case.

**Recent propagation failures — the big one was uniform, per-consumer ones were all superseded.** No open `propagation-drift` issues (last closed #1087, 2026-08-22). The window's large failure was uniform across all eight consumers: the `63795db` wave was closed everywhere on 2026-08-29 — the documented #1153 break where the parity suite's Phase 4b probes assumed the automation was enabled — fixed at source and re-cut as `0e203d0`, which merged everywhere, followed by `2e255194`. That is the fix-at-source / `--recreate-existing` procedure working, and being uniform it does not move the relative ranking. Off-cohort per-consumer closures, all superseded by later merged re-cuts: `fiveacross` #1024 (`lint`, `deep-safety (consumer)`, `deep-safety (residue)`, `Merge clearance gate`, `Codex P1`) — the residue class, and the sharpest per-consumer signal in the window; `device-source-of-truth` #167 (`Contract Gate`, `Frontend (Smoke + Coercion)` — consumer-local CI meeting a propagated payload); `nathanpaynedotcom` #864 (`Codex P1`) and #833 (`build-and-test`); `friends-and-family-billing` #416 (`test`).

**New operational constraint recorded in the doc.** § Wave audit requires the canary to keep the full advisory CodeRabbit pass (opened *without* `--coderabbit-ignore`). `fiveacross` structurally cannot supply it, so a wave canaried there would get no advisory pass at all rather than an empty-but-real one. It holds wave 0 in the *fan-out* order while being disqualified from the *canary* role — those are separately chosen, and the doc now says so.

**Measurement hazard, recorded because it fails silently.** Under `zsh` an unquoted `$CONSUMERS` does not word-split, so `for c in $CONSUMERS` binds the whole list as one name, every per-consumer file read misses, and the consumer-to-consumer step prints no divergent paths — indistinguishable from a clean fleet. This bit during this review and produced a false "fleet agrees with itself" before the entry counts were checked. Iterate a literal list or read names on stdin, and confirm per-consumer entry counts are non-zero before believing a zero-divergence result. Now documented in the canonical doc alongside the `pipefail` and `.truncated` guards it sits with.

**Consumer refs behind this measurement** (recorded so the result stays re-derivable): overridebroadway `b9bfe04c`, nathanpaynedotcom `029b5cef`, matchline `51c72a6d`, device-source-of-truth `a49eaa0c`, friends-and-family-billing `fe5f035b`, swipewatch `1f5b43c5`, tadlockpsychiatry `21234188`, fiveacross `8a651e8f`. Full 40-character forms are in the canonical doc.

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
