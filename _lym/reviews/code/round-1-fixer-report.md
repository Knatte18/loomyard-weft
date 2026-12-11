---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- **F1** (commit `c69d9bee7`, with F4, since both touch the change description):
  `slackengine.TurnEndPath` now builds the path from `filepath.Dir(geom.ForwardingPath)`, the hub's Slack directory under the Bolt `.lym`.
  The unverified fact held: `shuttleengine`'s guarded paths are the provider account's files, the lym binary's directory and the user state directory (`internal/shuttleengine/tenter.go:435`), so none covers the hub's Slack directory.
  The area ruleset grants write on `HubRoot` (`internal/areaengine/ruleset.go:63`).
  Reworded: `TurnEndPath`'s doc comment, `TurnEndsDirName`'s comment and the closed-area paragraph above it in `geometry.go`, the line in `slackcli/doc.go`, and the bullet in `_lym/landing/summary.md`.
  No hook test was added: the finding is not a coverage gap, and the tier0 harness runs with no confinement.
- **F2** (commit `958b9852a`): `creelengine.SlackPostFirstLine` holds the mention drop, first-line cut, unescape and trim.
  `ParseKnockOffHeader` calls it, and `threadParentLine` and `namesOpenKnockOff` call it in place of `postedFirstLine`, which and `leadingMention` are deleted.
- **F3** (commit `9afa707f0`): `trackOperatorPosts` keeps the first read error over a run's posts and calls `Fail` once with it, else `Recover` once, per slug.
- **F4** (commit `c69d9bee7`): deleted `internal/slackengine/knockoffthread_test.go`, and dropped the `TestReminderLine` line from the change description.
  The change description passes `lym loom validate-description`.
- No test was added or changed, so no red-check applies.
- Checks: `go vet` on the four changed packages; `lym gate test` on `./internal/slackengine ./internal/creelengine ./internal/dobbyengine ./internal/slackcli` passed (2446 passed, 0 failed); `lym loom lint-comments` against the merge base with `main` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.
  It noted that the keyed knock-off and `split ready` reminder formatters are asserted nowhere after F4, and judged that a single-case gap the rubric excludes.
  I agree: the review itself named `knockoff_test.go:1261` as covering the keyed format, and the relay's quoting depends on the parse side, which stays covered.

## Disputed

None.

## Deferred

None.

## Rulings

None.
