---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1** (commit `1a84ab0cf`):
  - `internal/dobbyengine/severe.go`: `SevereState` gained `HeldAt` and `LiftedAt`.
    `holdSevere` sets and carries them, and `severeRun` takes the lift time when the recorded `HeldAt` is set and no pause covers the run.
  - A halt or question stall with no record that began before that lift counts its chase interval from it.
    `sameSevere` compares both times.
  - The covered branch of `severeRun` now keeps the whole `holdSevere` result.
    The review said that branch already went through `holdSevere`, but it kept only `.Stalls`, which would have dropped the two new fields.
  - `internal/dobbyengine/doc.go` and `_lym/landing/summary.md` say a stall first read after the lift counts from it too; `lym loom validate-description` passes.
  - `internal/dobbyengine/severe_test.go`: rows `AHaltOpenedUnderAPauseCountsTheIntervalFromTheLift` and `AQuestionAskedUnderAPauseCountsTheIntervalFromTheLift` in `TestSevereHalts_StallChase`.
- **F1, self-check** (second commit): comments in `severe.go`, `state.go` and `doc.go` say the memory also records pauses, and that a paused run records one whatever its level.

- **Comment repair** (third commit): the `RunState.Severe` comment in `state.go` wrapped mid-sentence, and is now two sentences, one per line.

Red-check: both new rows were run through tier 0 before the code change and failed, each chasing at 61 minutes instead of 71 (on the first probe after the lift).
This confirms the fact the review's `fix` key named as unverified.

Both rows reach the pause through the pause record.
No row drives a stall that opens while the run is listed paused; that branch shares `holdSevere`.

Gate: `lym gate test ./internal/dobbyengine` passed after each commit's changes, the comment repair included (807 passed, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM (a paused run now gets a memory at any level, against the `severeHalts` comment and `doc.go`): fixed differently.
  Both comments were reworded.
  The level gate it offered as an alternative was not added: the record holds no stall or post for such a run, and is cleared at the first running tick that reads the level off.
- fix-consistency, LOW (the `SevereState` and `RunState.Severe` comments name only posts and chases): fixed.
- fix-proposal, LOW (the same stale `severeHalts` comment): fixed, with the MEDIUM above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
