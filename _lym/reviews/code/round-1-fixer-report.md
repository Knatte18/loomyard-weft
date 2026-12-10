---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Line 540 is replaced as proposed, split into two sentences for the comment line-length lint. The proposed line 564 text, \"its settings hold the prompt-cache TTL env and the status line alone\", states the status line as always present, but command.go:639 adds it only when statusLine is non-empty, which OpenLaunch leaves empty when the lym binary does not resolve. The line now names the status line as conditional, agreeing with line 540."
---

# Round 1 fixer-report

## Changes

- **F1** (`a058c04a4`): `TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers` in `internal/shuttlecli/smoke_cachettl_test.go` now puts a probe variable, `CACHETTL_PROJECT_PROBE=project-layer-read`, beside the two `5m` keys in the project settings env.
  The prompt asks the session to run `printenv CACHETTL_PROJECT_PROBE` and write its output to the output file in place of DONE.
  After `w.finishDone()` the test reads the file and calls `t.Fatalf` unless the trimmed content equals the literal.
  The transcript assertion is unchanged.
  The unverified fact, that Claude Code passes a project settings env var into the Bash tool's environment in the forged hub, held: the test passed through the tier-3 gate (log `_bolt/.lym/gate/runs/20261210T160743Z-tier3-4183624.log`).
  So the `5m` project layer was in effect when every request asked for `1h`.
  Red-check: with the probe key renamed to `CACHETTL_PROJECT_PROBE_BROKEN`, the test failed at `smoke_cachettl_test.go:55` with `probe the session read from the project settings = ""; want "project-layer-read"` (log `20261210T160800Z-tier3-4185577.log`).
  The break was restored and `git diff` was empty afterwards.
- **F2** (`c716ee77c`, then `e04d368c4`, fixed differently): the package doc in `internal/shuttleengine/claudeengine/doc.go` now says an engine told no board directory writes a settings.json holding the prompt-cache TTL env, and that the file also holds the status line when the lym binary resolves.
  The outside-hub open-session line in the scope paragraph now says the same, with the status line conditional.
  The second commit came from the self-check below.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the `_lym/landing/summary.md` Tests bullet for the live test does not mention the new probe control. Deferred, see below.
- fix-proposal, LOW: the proposed F2 text for the scope paragraph called the status line unconditional, disagreeing with the code and with the other rewritten line. Fixed differently in `e04d368c4`, as the F2 disposition states.

## Disputed

None.

## Deferred

- Self-check fix-code-consistency LOW, stale change description: `_lym/landing/summary.md`, the `TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers` bullet under `## Tests`, should say the test also checks a probe variable from the project settings env, to show the `5m` layer applied, and that this control was red-checked.
  Reason: records under `_lym` are owned by the loop that spawned this round, and this fixer may not change them.
  The parent or the step that owns the change description closes it by updating that bullet.

## Rulings

None.
