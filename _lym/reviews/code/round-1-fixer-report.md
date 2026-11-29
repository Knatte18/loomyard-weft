---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the header sentence without the proposed clause \"as the pending-teardown settle and the remote-warp sweep run it\": it lists the current callers of pushOwedTagsByRule (pendingteardown.go:114, cleanupremotewarp.go:200), so a change of callers would leave this test file's header stale, and the header identifies the file's coverage without it."
---

# Fixer report, round 1

## Changes

- F1 (fixed differently), commit `f3c1d05e7`: the file header of `internal/fabricengine/remoteteardown_integration_test.go` now says the file also covers the push of the archive tags an earlier teardown left owed.
  Not made: the proposed clause naming the settle and the sweep as the callers, for the reason in the frontmatter.
  The test's doc comment is unchanged, as the review asked.

Verification, run before the commit:

- `lym gate test ./internal/fabricengine` (tier0): 766 passed, 0 failed, 439 skipped.
- `lym gate test --tier 1 ./internal/fabricengine -- -run TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock -v`: the test and its rows ran and passed, none skipped.

## Self-check

All four lenses returned a report.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
