---
dispositions:
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

- **F9**: added the row `AuthRefusalOnOriginIsClassAuthAndKeepsTheLocalCommit` to `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` in `internal/fabricengine/broadsync_test.go`.
  A pre-receive hook on the code bare prints GitHub's permission refusal, and the row asserts `ErrPushAuthRefused`, a `PushFailureAuth` record of the code repo, origin's code branch unchanged, origin's records branch at the records tip and the local code HEAD kept.
  It asserts no owed state, since the code shows none for auth.
  The doc comment lists the auth row, and `_lym/landing/summary.md` names the auth class; `lym loom validate-description` is ok.
  Red-checked: with the `OutcomeAuthRefused` case removed from `executor.go`, the row fails (`class other; want class auth`); the case is restored and `git diff` of `executor.go` is empty.
- **F11**: deleted `emptyRunLedger`, its methods, `installEmptyRunLedgerOnce`, `installEmptyRunLedger`, the gone row and the `sync` import from `broadsync_test.go`, and corrected the doc comment.
  `_lym/landing/summary.md` drops the gone class and says `TestPush_BoardReplay` in `internal/boardengine` holds it.
  The red-check is not needed: the change removes a test.
- **F10**: corrected the comments in `add.go`, `scratchlink.go` (two), `anchormove.go`, `revert.go` and `remove.go` as proposed.
  The self-check's affected-set fork found the same defect in `hubworkspace.go:31`, corrected in its own commit.
- Gate findings: the doc comment line that wrapped mid-sentence in `broadsync_test.go` (`Further rows are ... permission,`) is rewritten as two whole sentences.
- Gate: `lym gate test --tier 1 ./internal/fabricengine` passed, 53 of 53.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW: `hubworkspace.go:30-31` claims a test sets `hubWorkspaceBeforeLockHook`; fixed as proposed.
- fix-affected-set, other items: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
