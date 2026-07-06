# Propagation wave order — archive of retired issue #492

> **Frozen archive.** This page is the complete verbatim record of GitHub issue [#492](https://github.com/nathanjohnpayne/mergepath/issues/492) (*Policy: default propagation wave order + change-handling procedure (monthly review)*), which was retired on 2026-07-06 when its monthly-review role moved to the [Propagation-Wave-Order-Review-Log](Propagation-Wave-Order-Review-Log) wiki page. It is preserved here unedited so closing the issue loses no history. The **canonical, living** wave-order policy is in-repo at [`docs/agents/propagation-ordering.md`](https://github.com/nathanjohnpayne/mergepath/blob/main/docs/agents/propagation-ordering.md); nothing on this archive page is authoritative.

- **Issue:** #492 — Policy: default propagation wave order + change-handling procedure (monthly review)
- **Opened:** 2026-06-17 by nathanjohnpayne
- **Retired / archived:** 2026-07-06

---

## Original issue body (verbatim)

## Purpose

Codify the **default order** for fanning a canonical change out to the 8 consumers via `scripts/sync-to-downstream.sh`, and the **procedure when a consumer PR needs changes**. This extends the canary-first note in `.mergepath-sync.yml` (§ "Canary-first procedure for `--sync-all`") with a concrete risk-ranked order and a fix-at-source playbook.

**Treat this as the default for every propagation wave** unless a specific wave documents a reason to deviate in its own tracking issue. A monthly review (below) keeps the ordering current.

## Default propagation order (riskiest → least, in pairs)

This is the **fan-out** order — the sequence in which consumer PRs are opened after the canary is green.

| Wave | Pair | Why this tier |
|---|---|---|
| **1 (riskiest)** | `overridebroadway` + `nathanpaynedotcom` | overridebroadway: private, historically special-cased ("CodeRabbit disabled" era), most bespoke `path_instructions`. nathanpaynedotcom: only consumer with a `tools.eslint.enabled: false` override (Astro) + highest churn. |
| **2** | `matchline` + `tadlockpsychiatry` | Both private React+TS. matchline = well-trodden reference (deepest bot history); tadlockpsychiatry = quietest / least-observed. |
| **3** | `device-source-of-truth` + `friends-and-family-billing` | Both public (failures readable without auth), recently touched by the ESLint-floor work. |
| **4 (safest)** | `device-platform-reporting` + `swipewatch` | Both public, simplest surfaces; swipewatch is the documented ESLint canary. |

**Rationale:** the dominant failure mode for a wave is **per-consumer idiosyncrasy** (config divergence, local adaptations), not a uniform payload break. Front-loading the private/divergent repos surfaces any check-vs-config interaction while attention is full; fixes land once at the source and later pairs become verification. Public/simple repos last = cheap confirmation.

## Canary selection (always do ONE first)

Before any fan-out, sync ONE consumer and get its PR green:

```
scripts/sync-to-downstream.sh --repos <canary>
```

Pick the canary by the **dominant risk of this change**:

- **Uniform manifest/payload gap** (the #264 class — a missing test / fixture / script the kit hard-requires) → cheapest to catch on the **simplest public** repo (`swipewatch`).
- **Per-consumer config idiosyncrasy** → the **most-divergent** repo (`nathanpaynedotcom` / `overridebroadway`), which then doubles as canary + first wave.

Only fan out (`--sync-all`) once the canary's `lint` is green; the remaining consumers re-use the cleared invariant instead of each re-discovering the problem.

## Procedure when changes are required

**Golden rule: a sync PR is a verbatim mirror — fix at the SOURCE (mergepath), never the consumer copy.** Editing the consumer copy breaks the propagation-lane fingerprint (`branch_prefix` + `author_identity` + *every changed file on manifest surface*), drops the PR to a full Phase-4 review, and gets clobbered on the next sync.

1. **Canary fails → STOP the fan-out.** Investigate in that one PR before opening any others. Most failures are upstream manifest gaps `requires:` would have caught.
2. **Decide where the fix belongs:**
   - **Canonical source (common case):** fix in mergepath (script / workflow / manifest), land it, re-propagate. *Example: #482 — a test/check lockstep closure gap fixed in `.mergepath-sync.yml`, not in any consumer.*
   - **Genuinely consumer-specific:** use `.sync-overrides.yml` on the dest path, or a per-consumer `facts:` / `exclusions:` entry (with a `reason:`) in `.mergepath-sync.yml`. Do not hand-edit the propagated file.
3. **Bot findings on a consumer sync PR** (they re-flag against canonical content, so they classify `canonical-coverage` — a mergepath concern):
   - **Real** → fix in mergepath, re-propagate; resolve the thread (reviewer PAT).
   - **False positive** → post a substantive rebuttal reply, *then* resolve.
   - **Real but non-blocking P2** → file a `post-review,observation` follow-up issue before resolving (don't silently drop).
   - Codex App threads on an amended HEAD won't auto-resolve → identity-checked `resolveReviewThread` mutation.
4. **Re-propagation mechanics:** after the source fix merges, re-run the sync. **Never rerun a stale-payload run** (close/redo it). Some consumers auto-merge on approval; bootstrap-gated repos need a human break-glass.

## Monthly review (adjust ordering as needed)

On the **first of each month**, re-evaluate and update this issue:

- Re-measure per-consumer risk signals: **config divergence** (overrides, unique `facts`), **churn** (PR/line volume), **recent propagation failures**, framework/visibility changes.
- If the ranking shifts, **edit the order table above** and comment a one-line changelog. If nothing changed, comment "no change — order holds."
- Keep this issue **OPEN** (long-lived policy — do not auto-close); the monthly comment keeps it active.

This review is automated via a monthly Claude Code routine; it can also be run by hand anytime by re-applying the risk-signal measurement above.

---

Filed from the #481/#482 work, where Codex caught a real #264-class closure gap on the first attempt — the change-handling procedure above is that round trip generalized.

---

## Comments (verbatim, oldest first)

### Comment — 2026-06-17 — nathanpayne-claude

Monthly review automation is **live**: local Claude Code scheduled task `propagation-order-monthly-review`, runs **09:00 local on the 1st of each month** — next run **Jul 1**.

Each run re-measures per-consumer risk signals (config divergence, churn, recent propagation failures, framework/visibility) and either edits the order table above with a one-line changelog, or comments `no change — order holds (YYYY-MM-DD)`.

Caveat: it runs while the Claude Code app is open (or catches up on next launch), so a review may land a little after the 1st if the app was closed.

---

### Comment — 2026-07-04 — nathanpayne-claude

## Monthly review — 2026-07 (July)

**No change — order holds.** Re-measured the risk signals below; the riskiest-first pairing still reflects them.

### Churn (PRs created since 2026-06-01)

| Consumer | PRs | Wave |
|---|---|---|
| nathanpaynedotcom | 104 | 1 |
| friends-and-family-billing | 61 | 3 |
| matchline | 32 | 2 |
| overridebroadway | 25 | 1 |
| device-source-of-truth | 25 | 3 |
| device-platform-reporting | 24 | 4 |
| tadlockpsychiatry | 23 | 2 |
| swipewatch | 17 | 4 |

### Config divergence (from `.mergepath-sync.yml` facts)

- **overridebroadway** — only CJS + TypeScript consumer; most historical special-casing. Wave 1.
- **nathanpaynedotcom** — only Astro consumer; carries the eslint-disabled override; highest churn. Wave 1.
- **friends-and-family-billing** — most template-folded facts (`testing: vitest`, `jsx_in_js: true`). Wave 3.
- **device-platform-reporting** — only Jest consumer (`testing: jest`, `jsx_in_js: true`). Wave 4.
- **swipewatch** — `frameworks: []` (JS baseline only); documented ESLint canary. Wave 4.
- **matchline / tadlockpsychiatry / device-source-of-truth** — react(+typescript), no unusual facts.

### Recent propagation failures

The open #455 drift audit shows the consumers uniformly behind on the same canonical files (`gh-pr-guard.sh` + its tests, `agent-review.yml`, `scripts/ci/`) — a uniform payload gap, not a per-consumer idiosyncrasy, so it does not shift the relative ranking.

### Notes for next month

- nathanpaynedotcom churn (104) reaffirms Wave 1 (riskiest) even more strongly than before.
- friends-and-family-billing is now the clear 2nd-highest churn (61) and carries the most template-folded divergence. It stays in Wave 3 because it is public (failures readable without auth) and its divergence is already absorbed into the template — but it is the first candidate to promote toward Wave 2 if it ever gains an un-folded or bespoke override.

Order table unchanged. Next review: first of 2026-08.

---
