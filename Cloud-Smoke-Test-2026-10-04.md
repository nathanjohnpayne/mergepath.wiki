# Cloud smoke test, 2026-10-04: fleet verification

> **Point-in-time record.** The canonical statement of what a cloud session can do is [`docs/agents/cloud-environments.md`](https://github.com/nathanjohnpayne/mergepath/blob/main/docs/agents/cloud-environments.md). This page records one verification run against it and what that run found. It is not policy.

- **Surface:** `claude-cloud` (probe `surface_source: CLAUDE_CODE_REMOTE`), session `cse_01PPJ57Zd5eJC3zfgnFJGVre` ([transcript](https://claude.ai/code/session_01PPJ57Zd5eJC3zfgnFJGVre))
- **Window:** 2026-10-04 00:17Z–00:29Z
- **Mergepath default branch tested:** `795919d35261fb3e581fbdefa4eb9d978080cd94`
- **Mode:** verification only. No fixes were made during the run.

## Verdict

**No.** Mergepath's cloud path does not work end to end in this environment. Neither write PAT is provisioned, so every author and reviewer write was refused. Separately, three things are wrong in Mergepath or in how the container is described:

- **GraphQL detection is stale:** the probe and helpers don't recognize the proxy's current GraphQL refusal message.
- **Second-branch push:** the documented ceiling did not hold; the proxy accepted the push.
- **Wrong `yq`:** the cloud image's `yq` isn't the one the scripts expect, which breaks one cloud test suite.

The fleet is not cloud-ready: every row below has FAIL cells.

## Fleet table

| Repo @ tested SHA | Attach | Read | Author write (422) | Reviewer write | GraphQL | Cross-repo | Drift | SessionStart hook | Local tests | Default-branch CI |
|---|---|---|---|---|---|---|---|---|---|---|
| mergepath @ `795919d` | PASS (primary) | PASS | FAIL¹ | FAIL¹ | BLOCKED² | BLOCKED³ | PASS (source) | PASS | FAIL⁴ | PASS⁵ |
| matchline @ `c210cb5` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| nathanpaynedotcom @ `05ae0bb` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| overridebroadway @ `157e178` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| friends-and-family-billing @ `2bf240f` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| swipewatch @ `2367340` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| tadlockpsychiatry @ `29af4c2` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | PASS |
| fiveacross @ `fbeaf99` | PASS | PASS | FAIL¹ | FAIL¹ | BLOCKED² | PASS⁶ | PASS (0) | FAIL | FAIL⁴ | UNTESTED⁷ |

1. The probe measured `no-verified-token (resolver exit 3)` on every repo. On Mergepath the wrappers refused with exit 3. The 422 check never reached the network, so it could not be calibrated and was not run against consumers.
2. This is the documented proxy ceiling (403). But the probe calls it a credential problem rather than the ceiling; see failure 2.
3. Before attaching anything, `--cross-repo nathanjohnpayne/matchline` was refused with 403. After attaching, the probe reached all seven consumers (200), so attachment is what grants cross-repo access. The probe's default target, `octocat/Hello-World`, stays at 403.
4. `test_cloud_environment` (30/30) and `test_agent_capability_probe` (89/89) pass everywhere. `test_local_agent_handback` aborts with rc 2 everywhere because of the `yq` flavor; Mergepath's `check_op_preflight_contract` fails for the same reason. `check_gh_as_author` and `check_self_approval_detector` pass.
5. Push CI on `795919d` is green (repo-lint, prose wrap, OWL). The three red runs among the last 20 are PR-scoped jobs GitHub files under `main`: Codex P1 Gate on PR #1736, and a Required Check Publisher run that reported "infra errors" for PR head `b46063b`.
6. With attachment, the consumer was reachable from the Mergepath session.
7. `main` moved to `b483e67` during the run. At `fbeaf99`, `repo-lint` was still in progress and `app-ci` was cancelled because a newer push superseded it. The last 20 completed runs on `main` were all successful.

## Failures, ranked by severity

1. **The write credentials are not provisioned (credential scope; fix in claude.ai settings).**
   - `OP_PREFLIGHT_AUTHOR_PAT`, `OP_PREFLIGHT_REVIEWER_PAT` and `MERGEPATH_AGENT` were all unset. The only token in the container was the `proxy-injected` placeholder.
   - Both wrappers refused that placeholder before any write (step 3 passed). Nothing ran: the trace markers were never created.
   - **Consequence:** the draft PR could not be created, so `human-hold`, the author comment, the reviewer review, the no-self-approve guard, byline read-back, the thread reply, the handback post, the 422 calibration and the close-out are all FAIL or UNTESTED, not passes.
2. **The GraphQL ceiling detection is out of date (genuine Mergepath bug).**
   - The proxy now answers `GitHub GraphQL is not available from Claude Code sessions; use the REST API…`. `scripts/lib/graphql-ceiling.sh` and the probe match only `not enabled for this session`. The test fixtures use the old wording, which is why the suites stay green.
   - Effects:
     - The probe reports `viewer query returned 403`, and the SessionStart hook tells the session to "fix the credential".
     - `resolve-pr-threads.sh 1704 --list` exits **2** ("GraphQL query failed") instead of the documented 6.
     - Its repo auto-detection (`gh repo view`) also fails until `--repo` is passed explicitly.
   - The new message also advertises REST "CCR" routes, including `POST …/pulls/{n}/ccr/comments/{id}/resolve`. That may be a native thread-resolution path, but it is a design question and was not tried.
3. **The second-branch push was accepted (the ceiling did not hold; doc and probe bug, or the proxy changed).**
   - `git push origin HEAD:refs/heads/cloud-smoke-test/second-branch` exited 0, and `ls-remote` confirmed the branch at `d9667ca`.
   - The probe's `push-multi-branch` answer has basis `documented`; it is never measured, so it reported "no" for something that worked. This is a single observation, so re-verify before relying on it for propagation waves.
4. **The cloud image's `yq` is the wrong flavor (tooling, plus Mergepath robustness).**
   - `/usr/bin/yq` is the Python jq wrapper (`yq 0.0.0`), not mikefarah v4.
   - `test_local_agent_handback.sh` only checks that some `yq` exists, then uses mikefarah-only `-o=json` and dies.
   - `cloud-environments.md` says `yq` is pre-installed, which is misleading. `scripts/lib/ensure-yq.sh` only installs mikefarah `yq` in CI.
   - **Runtime risk (likely, not exercised):** `coderabbit-should-invoke.sh`, `coderabbit-wait.sh`, `resolve-pr-threads.sh` and `feedback-policy-helpers.sh` also call `yq`.
5. **The SessionStart hook is not wired in any consumer (hook wiring, expected).** All seven consumers have only a `PreToolUse` entry in `.claude/settings.json`, which is not propagated.
6. **Cloud commits are authored as `Claude <noreply@anthropic.com>` (doc and setup gap).** That identity comes from the container's global git config and contradicts the rule that all agents author as `nathanjohnpayne`. `cloud-environments.md` does not mention commit identity.
7. **Two misleading error messages (minor Mergepath bugs).**
   - `dispatch-thread-resolution-lane.sh` exits 4 saying the author PAT "needs Contents: write" when no PAT exists at all.
   - The wrappers' remediation text says "run gh auth login… or warm op-preflight", which the cloud doc explicitly says not to do in a cloud session.

There were no transient failures, and neither the proxy's identity nor any PAT hit a rate limit (no PAT was ever used).

## Smallest next steps

| Blocker | Next step | Where |
|---|---|---|
| 1 | Set `OP_PREFLIGHT_AUTHOR_PAT` (fine-grained, the eight repos), `OP_PREFLIGHT_REVIEWER_PAT` (classic `public_repo`, `nathanpayne-claude`) and `MERGEPATH_AGENT=claude` on the environment, then rerun this smoke test | claude.ai settings |
| 2 | Match the new refusal text in `graphql-ceiling.sh` and the probe, and add it to the fixtures | local |
| 3 | Delete the leftover `cloud-smoke-test/second-branch` branch; decide whether the probe should measure multi-branch push; update the doc | local |
| 4 | Have `cloud-setup.sh` (or the environment setup script) install pinned mikefarah `yq`; make the suite fail or skip clearly on the wrong flavor | local, then claude.ai settings |
| 5 | Add the `SessionStart` entry to each consumer's `.claude/settings.json` | local (or cloud once 1 is fixed) |
| 6 | Set commit identity through the environment (`GIT_AUTHOR_*` only; leave the committer as `noreply@anthropic.com` so commits stay signed), never in repo-local config; document it | claude.ai settings, plus a local doc change |
| 7 | Fix both messages | local |

## Appendix: evidence

- **Credentials** (names only): both `OP_PREFLIGHT_*` PATs unset; `GH_TOKEN`/`GITHUB_TOKEN` held the placeholder `proxy-injected`; `MERGEPATH_AGENT` unset, so the reviewer identity defaulted to `nathanpayne-claude`.
- **Probe** (00:17:59Z): `surface: claude-cloud`, tier `read-only`, ambient credential class `brokered`.
  - read: granted, 200
  - author-writes and reviewer-writes: no-verified-token
  - graphql: 403 (with the new ceiling text)
  - cross-repo: `octocat/Hello-World` 403
  - push-multi-branch: documented "no"
- **Ambient-token refusal (step 3):** `gh-as-author.sh -- gh api repos/…/mergepath` gave exit 3: "ambient GH_TOKEN did not verify as a user-held credential for nathanjohnpayne". The reviewer wrapper gave the same for `nathanpayne-claude`.
- **Write round trip (step 4):** commit `d9667ca` (`artifacts/cloud-smoke-test/20261004T002131Z.md`) pushed to `claude/mergepath-cloud-smoke-test-h71tx6` at 00:21:37Z. The PR body passed `validate-pr-body.sh` (exit 0). `gh-as-author.sh -- gh pr create --draft …` returned exit 3, and the PR list for that branch was empty.
- **Ceiling paths (step 5):**
  - `resolve-pr-threads.sh 1704 --list --repo …` returned exit 2.
  - The second-branch push exited 0.
  - `dispatch-thread-resolution-lane.sh 999999 --no-wait` returned exit 4, and no `repository_dispatch` run was created; the latest was dated 2026-09-30.
  - `post-local-agent-handback.sh 1704 … --print` exited 0 and rendered correctly (head, accounting 10/10, session URL).
- **422 calibration (step 6):** `gh-as-author.sh -- gh api -X POST …/pulls` with a nonexistent head returned exit 3. No PreToolUse guard intervened.
- **Consumer fan-out:** all seven `add_repo` calls (push access) succeeded and the shallow clones were clean. Propagation compared 25 canonical paths (12 seed paths plus their transitive `requires:`) against Mergepath `origin/main` with `cmp`.
- **Left behind for a local session:** `claude/mergepath-cloud-smoke-test-h71tx6` and `cloud-smoke-test/second-branch`, both at `d9667ca`. No PR, comment, label or consumer-repo write was made. The step 7 results comment could not be posted because no PR exists; this page stands in for it.

## Follow-up, same day

- Deleting `cloud-smoke-test/second-branch` from the cloud session was refused (HTTP 403), although creating it had been accepted. The branch is still on GitHub for a local session to delete.
- Fixes for failures 2, 3, 4 and 7, and the documentation side of 6, are on the session branch `claude/mergepath-cloud-smoke-test-h71tx6`. The throwaway smoke-test commit was removed from that branch first.
- Correction to the fix for failure 4: the pinned mikefarah/yq must be v4.53.6, the version CI runners actually run, not v4.44.3, which `scripts/lib/ensure-yq.sh` pins but CI never executes. Under v4.44.3, `check_sync_manifest`, `check_resolve_pr_threads` and `check_doc_ownership` fail, on `main` as well.
- This run is a partial measurement for [#1601](https://github.com/nathanjohnpayne/mergepath/issues/1601), the Claude cloud acceptance item of the cloud-sessions epic [#1057](https://github.com/nathanjohnpayne/mergepath/issues/1057). Its write criteria wait on credentials ([#1600](https://github.com/nathanjohnpayne/mergepath/issues/1600)) and byline readback ([#1542](https://github.com/nathanjohnpayne/mergepath/issues/1542)).
