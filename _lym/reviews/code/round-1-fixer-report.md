---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed `want` field of type `dobbyengine.HubSlots` on every row is replaced by an `otherRuns int` field that defaults to 0, so the seven existing rows stay unchanged; the table asserts the same `{MaxRuns: 8, OtherRuns: otherRuns}` value."
  - id: F5
    disposition: fixed
---

## Changes

- **F1, F5** (`d77b11053`, `6cfb53ac5`): `stampRunningBuild` is deleted.
  `copyHub` and `copyRegistered` stay as thin forwarders to `hubforge.CopyHub` and `hubforge.CopyRegistered`, the first option of the finding's fix;
  replacing their ~45 call sites would touch twenty-odd files for no behaviour change.
  The unused imports are gone.
  The comments at `hubtemplates_integration_test.go` (`alphaBetaHub`) and `teardownpush_integration_test.go:192` now say the serial tests add no template beyond the closed `.` shape.
  `_lym/landing/summary.md` loses its "Stamped copies" bullet and its stamp design decision, and its serial-phase bullet matches the comments.
  It also gains a note that the after-measurements predate this round.
  `lym loom validate-description` passes.
- **F2** (`77e7e390a`): `TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold` gets a `livePause` field and the row `RunCoveredByALivePauseWithAHoldReadsCoveredSincePausedWithTheHold`.
  It writes a live entry for scope `subject` through `pauserecord.Update` and asserts `Covered`, `PausedSince` and `PauseHold` against literals.
  The header names the pause hold again.
  Red-checked: `dobbyreads.go` passing `record.CoverageOf("other-"+slug, now)` made that row and its parent fail at tier1; restored, the tree matches the commits.
- **F3** (`a065b550c`): the table gets an `otherRuns` field and the row `ARunThatHoldsASlotCounts` wanting `{MaxRuns: 8, OtherRuns: 1}`.
  The test is renamed `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone`.
  Red-checked: `HubSlots` returning `OtherRuns: 0` failed only that row at tier0; restored.
  The reviewer's unverified premise holds: the row reads 1 on the temp-dir prime.
- The package passes tier1 (1310 passed) and `go vet`; the touched comments pass `lym loom lint-comments`.
  The comment lint was reported late on the first commit, and `6cfb53ac5` fixes the one finding.

## Disputed

None.

## Deferred

F4 is `decision`-class and went to the parent; it is not reported here.

## Rulings

None.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the summary's measurements predate the fix round; fixed by a note in the summary's measurement bullets.
- fix-proposal, LOW: the F3 counting row may count through the unreadable-record path on a temp-dir prime; no change.
  The row still fails when the run is dropped before the leave-out rules, which is the premise of F3, and the code at `dobbyreads.go:196-202` counts both paths alike.
- fix-proposal, LOW: the same stale measurements as fix-consistency; fixed by the same note.
- fix-affected-set: no findings.
