---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

All three findings share `internal/sheddriver/tackler.go` or `tackler_test.go`, so they form one group and one commit: `7db3afafb`.

## Changes

- **F1**: `settleExisting`'s verdict-on-disk branch (`tackler.go:158-165`) stops the owned marker's guid when the marker reads cleanly, belongs to this attempt and holds a guid.
  Otherwise it stops `attempt.StrandGUID`; a marker read error never fails the call.
  Added the `TestTacklerCall_Rerun` row "verdict on disk with an owned marker ends the marker's strand".
  Red-checked: with the branch stopping `attempt.StrandGUID` again, the row failed with `stopped strands = [old-guid old-guid]; want [marker-guid]` (the doubled entry comes from the combined break of the self-check run's third break, noted below).
- **F2**: `attachAndConclude` and `concludeWait`'s re-attach not-found exits now run `stopAndConclude`; the guid and `stop` are set before the not-found test.
  The `TestTacklerCall_Rerun` row "attempt with no live run and no verdict reads hand-back missing" expects `wantStopped: ["old-guid"]`.
  Red-checked: with the `attachAndConclude` exit back on `conclude`, that row failed with `stopped strands = []; want [old-guid]`.
  The `concludeWait` re-attach not-found exit has no test row of its own.
- **F3**: `agentFake` has a `runStops` field counted in `agentFakeRun.Stop`, and `TestTacklerCall_SpawnPath` asserts `runStops + len(stoppedGUIDs) == wantStarts`, keeping the no-live-strand assertion.
  Red-checked: with `stopAndConclude` calling `stop()` twice, the verdict rows failed with `stops = 2; want 1, one per started strand`.
  The three breaks were applied together in one run, 16 rows failed, and each was restored; `git diff` then showed only the intended changes.
- `lym gate test ./internal/sheddriver` passes (tier0, 0 failed) and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings; it notes `internal/shedarbiter/call.go` has the same unstopped `conclude` pattern for the arbiter role, outside this change set.
- fix-proposal, LOW: F2 also stops a strand when no verdict landed, which could end a held strand with no verdict. Fixed as proposed, no change:
  the review asks for the stop on both not-found exits and for the row's `wantStopped`, the attempt is handed back as missing and has no later consumer of that strand,
  and the held-strand case rests on a reading of `strandRemovable` that no test or caller shows broken.
- fix-proposal on F1 and F3: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
