---
dispositions:
  - id: F7
    disposition: fixed-differently
    reason: "The proposed permkit.Chmod of board.json fails the board's owner reads (ReadOwners in RunOwner) and the PullBolt refresh before DoneWrite or pushParent runs, so the skip at parent.go:563-566 is never reached; with the skip disabled the subtest still passed. An unreachable board origin fails PullBolt the same way. The fix provokes the failure with a pre-receive hook on the board's origin that rejects pushes."
---

## Changes

- F7, commit `ffb117819`: `internal/loomcli/parentpush_integration_test.go` drops `failDoneWriteOf` and the `encoding/json` import.
  The new helper `makeBoardOriginRefusePushes` installs a `pre-receive` hook in the board's origin, so fetches succeed and the board's push is rejected.
  Both subtests use it; the real `DoneWrite` then returns a board error that is not `ErrTaskNotFound`.
- `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` no longer asserts `one` is not done or calls `requireRefusal`.
  The board keeps its commit locally on a rejected push, so `one` reads as done, and the bolt keeps a failed-push record of class `other`.
  It asserts origin's tip kept, one's landing standing and no failed-push record of the code repo.
- `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` asserts the error is non-nil and not `ErrTaskNotFound`, and drops the done assertion for the same reason.
- Red-check: with the `onOrigin` skip in `pushParent` disabled, `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` failed under `lym gate test --tier 1 ./internal/loomcli -- -run TestParentPush/...`.
  `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` does not depend on the skip and passed, as expected.
  The skip was restored and `git diff` showed only the test file.
  The full `TestParentPush` passes under tier 1 (26 of 26).
- F1 is `decision`-class and held by the parent; not touched.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.

## Self-check

- fix-code-correctness, LOW: the two rewritten subtests take about 8 s each, since the board's rejected push retries with a real `time.Sleep` backoff that `boardengine` does not expose for injection. Deferred: closing it needs a production seam in `boardengine` outside this finding's scope; the parent can decide whether to add one.
- fix-proposal: no findings; its two side observations repeat the slow-subtest point and note that the hook needs a `/bin/sh` and the bare repo's `hooks/` directory, which the passing runs show exist.
- fix-consistency: no findings.
- fix-affected-set: no findings.
