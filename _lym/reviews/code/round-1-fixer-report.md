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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: The review proposed an inline closure at both call sites that takes the hook; the fix makes the closure's body a named function, `runHoldSetterHook`, which takes and runs the hook, so the two setters share it. The effect is the same, since the hook is taken only when the push is reached.
---

# Round 1 fixer-report

## What changed

- **F1, F2, F6** (commit `7dbab9be9`, one group over `boltreplay_integration_test.go`, `originreconcile_integration_test.go`, `pushreplay_integration_test.go` and `endedset_integration_test.go`):
  - F1: the field-conflict step left `TestBoltReplayByEntry` and became the third step of the serial `TestBoltReplay_UnderAReplacedBoardReplayer`, which now calls `logcapture.Capture` before `runInOrder`.
    `TestBoltReplayByEntry` keeps `t.Parallel()` and no longer captures the logger, and its first subtest is renamed to drop the moved scenario.
  - F2: `endedRow` carries `wantState` and `wantRemoved`, and `requireEnded` checks both.
    The pruned, land, raddlefile and mine rows expect `EntryActive`; the rows read from the base as removed expect `EntryEnded` with removal; the second subtest's rows expect `EntryEnded`, removed for landed, finalize and snapshot.
    Land, raddlefile and mine read `EntryActive` in the full run.
  - F6: the three pushreplay tests alone on a hub assert over every failed-push record through a new `failedPushes` helper.
    The set-aside tag lists of the replacer test and `TestEndedSetOnOrigin` are exact over `set-aside/*`, sorted on both sides.
    The landed pair's mutation filter stays, because the shared hub forces it, and its `Loosened-Check:` trailer is on `7dbab9be9`, with the measured cause added in the empty commit `2d71aa455` (26 mutations in the report, 8 of them the landed pair's).
- **F4** (`34a186c85`): `TestHoldWrites` ends its adopt-fix-clear subtest with a refused adopt over osl46's plain hold, requires a `*HoldRefusal` naming osl46, and asserts origin's head stays.
- **F7** (`e46bb982e`): `FixHold` and `ClearHold` pass `func() { runHoldSetterHook(boardDir) }`, which replaces `takeHoldSetterHook`; a stored hook is taken only when `beforePush` runs.
- **F5** (`2b0aca689`): `DeferredPush_RetriedPushLands` is a two-row table, and the new row `ClaimPushStillAheadIsKeptForTheBoardPusher` holds the lock throughout and asserts one wait, a nil error, beamer recorded, the claim status in the local board and none on origin.
  `SpawnSync` stayed a no-op in the test binary, and the row passes.
- **F3** (`21c5c86c8`): the README line and the report's outcome no longer name `internal/fabriccli` or `ts-fabriccli`.

Verification: `lym gate test --tier 0 --tier 1 ./internal/boardengine` passed with 0 failures before the commits; comments linted clean with `lym loom lint-comments`.

## Red-checks

Each break was made in the working tree after the commits, run through `lym gate test --tier 1 ./internal/boardengine -- -run ...`, and restored; `git diff` was empty after the restore.

- `entry.Removed = false` in `internal/fabriccore/originended.go`: `TestReconcileOrigin_EndedRuns` failed on the `raddleback`, `removed` and `removedraddle` rows (`wantRemoved`) and on the landed pair's subtest.
- The `"field"` log key renamed in `internal/fabricengine/bolt.go`: the moved step of `TestBoltReplay_UnderAReplacedBoardReplayer` failed on the log lines it reads.
- `afterOwnerPush`'s claim branch returning an error: `TestSetOwners/DeferredPush_ClaimPushStillAheadIsKeptForTheBoardPusher` failed with `SetOwners() error = broken`.
- `WriteAdopt` clearing the holds and saving on a refusal: `TestHoldWrites/AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn` failed on the new refusal assertion and on the head assertion, since origin's head moved.

Not red-checked: the F6 widenings (every failed-push record, exact `set-aside/*` lists, the `F2` `EntryActive` rows).
They only strengthen assertions that existed, and no plausible defect in the code they cover makes them fail that the old filtered assertions would not.

## Disputed

None.

## Deferred

None.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the `Loosened-Check:` cause on `7dbab9be9` was a description and named the top-level test — fixed, by the measured trailer in `2d71aa455` naming the subtest.
- fix-proposal: LOW, the same trailer cause — merged with the fix-consistency finding and fixed.
- fix-affected-set: no findings; it did not judge `originreconcile_integration_test.go:741`, which the review did not name.

## Rulings

None.
