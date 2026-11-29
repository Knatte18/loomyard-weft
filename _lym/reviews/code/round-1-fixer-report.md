---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed reason, held no entry 10s after the wait began, is false for an entry present at 10s that left later; the reason now says the file holds no entry at least 10s after the wait began (internal/kwinplace/parentwait.go:48-51)."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (`internal/kwinplace/flow.go`): the waiting line logs `absent_wait` after `until`.
- **F2** (`internal/kwinplace/parentwait.go`, `internal/kwinplace/flow_test.go`), fixed differently.
  Not made: the proposed wording `held no entry of %q %s after the wait began`.
  `awaitParent` reads `found` from the latest read only,
  so an entry present at the 10s mark that leaves at 60s would be reported as absent at 10s.
  Made: `the places file holds no entry of %q at least %s after the wait began`,
  with the `NoParentEntry` row and the `awaitParent` doc comment matching it.
  The change description's list of give-up reasons is reworded the same way.
- **F3** (`internal/kwinplace/flow.go`): the wait guard is `if needsAnchor {` again, and the comment above the loop stays.
- **F4** (`internal/kwinplace/flow_test.go`): added the `ACancelLogsNoGiveUp` subtest.
  It was not run against the code with the `ctx.Err() == nil` term removed.

- **Gate finding** (`internal/kwinplace/parentwait.go`): a comment line this round added wrapped mid-sentence.
  The `awaitParent` doc comment now states the absent bound in whole sentences, one per line.

Commits: `fbb5d0b31` (F1, F3), `da8bb1db2` (F2, F4) and `8ee960dff` (gate finding).

`lym gate test ./internal/kwinplace`, run again after the comment change, ran tier0: 153 passed, 0 failed, 2 skipped.
The skips are `TestContract_TheRealKWinAnswersAsRecorded` and `TestContract_TheRealKWinAppliesAsRecorded`.
`lym loom validate-description` is run after the last edit of the change description.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the change description's test bullet did not name the cancel check. Fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
