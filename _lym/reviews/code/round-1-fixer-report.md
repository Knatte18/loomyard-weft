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

## Changes

Each finding is its own commit; none shares a changed file with another.

- **F1** (`1c948a3ee`): `internal/boardengine/originreconcile_integration_test.go` asserts the run-scope no-pair error with `errors.As` against `*fabriccore.Refusal`, and imports `errors` and `internal/fabriccore`.
  Red-check: with `originTargets` returning `errors.New(choice.Refusal.Error())`, `TestReconcileOrigin_OwnedElsewhere` failed at the changed assertion in tier 1.
- **F2** (`8925b2408`): `OriginTargetFacts` gains `UnreadMarkers`, and the `DetachedBranches` doc now says the branch is empty when no marker stands.
  `ChooseOriginTargets` skips an unread detached worktree with its records branch, and its doc says so.
  `originTargets` in the engine logs the failure, sets `UnreadMarkers`, and no longer writes an empty branch for it.
  `TestChooseOriginTargets` gains the row `UnreadMarkerLeavesTheDetachedPairOutWithItsRecords`.
  Red-check: with the `UnreadMarkers` skip removed, that row failed in tier 0, the pair `b` listed against the wanted `[a]`.
- **F3** (`3b1582391`): the body of `TestJudgeWarpJunctions` moved into `TestJudgeJunctionsHealth` as the subtest `WarpVerdict`, with its four rows and `t.Parallel` calls.
  Red-check: with the `warp ` prefix removed from `JudgeWarpJunctions`, the `ConfigLoadFailureIsNamedAsWarp` and `UnhealthyJunctionIsNamedAsWarp` rows failed in tier 0.

Every break was restored by editing the code back, and `git diff` was empty before the forks ran.
The gate passed in tier 0 for `internal/fabriccore`, `internal/fabricengine` and `internal/boardengine`, and in tier 1 for `TestReconcileOrigin` in `internal/boardengine`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
