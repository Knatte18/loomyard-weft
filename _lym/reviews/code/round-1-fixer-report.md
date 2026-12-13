---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed two comment lines were not used: `lym loom lint-comments` refused their line break as a wrapped break. The comment states the same three exit codes in two other sentences."
---

## Changes

- **F1** (`9debb4dab`): `firstPassExited` in `internal/dobbyengine/starts.go` clears `StartState.BoardSynced` when an unclaimed first pass exits with a code other than `PassExitBoardPushDeferred`, and logs a failed write.
  The `BoardSynced` doc in `internal/dobbyengine/state.go` says how long the flag holds.
  The deferred-push subtest of `TestStartReady_RefusalsAndBackoff` now runs deferred, covered, deferred, deferred: two syncs, then the refused start.
  The third exit is `PassExitCovered` rather than the proposed `PassExitDriverLive`, since a covered exit sets no backoff for the subtest to wait out.
  Red-checked: with the clear removed, the subtest ran and failed with 1 sync and 3 passes where it wants 2 and 4.
- **F1 follow-up** (`83e5d96cb`, from the self-check): the package doc, the docs of `firstPassExited`, `syncBoardForStart` and `BoardSynced`, and the subtest name say the refusal is for a deferred push that directly follows another one.
- **F2** (`60a71ea64`): the `catchUpRefusal` doc in `internal/battencli/catchup.go` names the exit code of a deferred board push.

## Self-check

- fix-code-correctness, LOW, docs still say the deferred push is tolerated once per entry: fixed.
- fix-code-consistency, LOW, docs still say the sync is answered once per entry: fixed.
- fix-code-consistency, LOW, subtest name says a second such exit is refused: fixed.
- fix-proposal, LOW, stale once-per-entry docs and subtest name after F1: fixed.

## Disputed

## Deferred

## Rulings
