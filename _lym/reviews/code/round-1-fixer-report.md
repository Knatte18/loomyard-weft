---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Reordered both branches as proposed, but did not keep the bolt-hold way forward for an entry with a hold reason: that entry is not lifted when the adopt's hold clears, it becomes a hold. Its refusal and held line say to wait for the adopt's hold to clear and then run lym tender resume <slug>."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The arm that keeps an unanswered hand-back across a new pause keeps the earlier episode's Since instead of taking the new PausedSince, which would forget a hold set and lifted between the old lift and the new pause."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence alone says dobby resumes a run a pause intent still holds, which liftResumable refuses; the text names that exception too."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The done-run drop is asserted on nextPauseEpisode directly: a done run with no pass in flight is deleted from the state record before the episode is read, so a drivePasses row asserting a nil Pause would pass with the branch removed."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F15
    disposition: fixed
---

## Changes

Commits: `e32bf58e5` (F5), `071073dbc` (the other findings), `a3307a3ab` (self-check) and `08d378240` (gate repair).
The change description `_lym/landing/summary.md` is edited and passes `lym loom validate-description`.

- F1, F2: `CoveredError` and `heldLine` test the bolt-hold caller before the hold reason; rows in `TestCoveredError`, `TestWaitUncovered`.
- F3: `Coverage.HoldLiftedAt`, `RunView.HoldLiftedAt`, `PauseEpisode.Since`; a `TestDrivePasses_PauseLiftLeavesAlone` row and `CoverageOf` rows.
- F5: `contracts/orchrole/orch-role.md` item 2.
- F6: three rows in the `DobbyRuns` integration test for the pause time, hold, last lift and newest-entry time.
  The unverified fixture helpers: none exist for the pause record or history, so the rows write both directly.
- F7: subtest `ALiftPassThatLeavesTheRunRunningHandsItToNormalDriving`.
- F8: blast radius is `hub`.
- F9: the listed texts, the `boltHoldRefusal` message and its exact-message assertion, `docs/overview.md`.
- F10, F15: `rewriteBoltHold` replaces `keepAsHold`, reports whether it changed an entry, and moves a hold between machines in place.
  The moved-hold row of `TestSyncBoltHold` now also asserts pause time and sessions.
- F11: lift-refusal rows and `TestNextPauseEpisode_DropsTheEpisodeOfADoneRun`.
- F12: `TestPause_AnAlreadyPausedSlugAnswersAlreadyPausedAndKeepsItsEntry` also runs `pause <slug> --hold <reason>`.
  The unverified harness is `verb` and `liveEntries` in `cli_test.go`.
- F13: `stoppedWhileCovered` compares to the second.

Gate: `lym gate test` on the changed packages, tier 0 and tier 1, with no failure.
The runs after the self-check edits covered `dobbyengine`, `tenderengine`, `adoptcli`, `pairteardown` and `contracts/stencils`.

Gate repair: the round's comment lines that wrapped at a fixed column or reached 120 characters are broken at sentence boundaries,
in `adoptcli/holdcheck.go`, `dobbyengine/passes.go`, `pauserecord/record.go` and `tenderengine/bolthold.go`.
Only comments changed.
`lym gate test` then ran tier 0 on `adoptcli`, `dobbyengine`, `pauserecord` and `tenderengine` with no failure.

## Self-check

All four forks returned a report.

- fix-code-correctness, LOW, summary's "never resumed" bound against the to-the-second comparison: fixed; the summary states the same-second exception.
- fix-consistency 1, MEDIUM, role text omits a pause intent: fixed.
- fix-consistency 2, LOW, `holdcheck.go` texts: fixed.
- fix-consistency 3, LOW, `HoldsParentLock` doc: fixed.
- fix-consistency 4, LOW, ambiguous sentence in `dobbyengine/doc.go`: fixed.
- fix-affected-set 1, LOW, `HoldsParentLock` doc: fixed (duplicate of consistency 3).
- fix-affected-set 2, LOW, `holdcheck.go` texts: fixed (duplicate of consistency 2).
- fix-affected-set, outside its sets, no severity, `pairteardown/skip.go` says a bare resume lifts every live entry: fixed.
- fix-proposal 1, MEDIUM, F13 also counts a stop made just before the pause in the same second: fixed by stating the exception in the summary and the doc comment.
  The truncation stays: history times hold whole seconds, so the two orders cannot be told apart,
  and a stop the pause caused within its first second is the likelier case.
- fix-proposal 2, MEDIUM, F7's test comment claims too much of batten: fixed; the comment is narrowed to the path that retries.
- fix-proposal 3, LOW, role text omits a pause intent: fixed (duplicate of consistency 1).

## Disputed

## Deferred

## Rulings
