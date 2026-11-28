---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Round 2 fixer-report

Each finding's premise held against the code, and each was fixed as proposed.

## Changes

- **F16** (card 8): `landingBranches` reads a detached checkout's task branch from the detach marker, and otherwise from `NewTopology(cfg).PairTaskBranch(location, location.WorktreeName)`, with cfg from `LoadConfig(ConfigDirs(location))`.
  A checkout on a branch resolves as today.
  `loomCLI.wireLanding`, `landingBranches` and `TestWireLanding_FillsTheLandingSeamsPerRecipe` are now under **Edit:**.
  `ReadDetachMarker`, `Topology.PairTaskBranch`, `NewTopology`, `LoadConfig` and `ConfigDirs` are under **Uses:**.
  The wireLanding test gains two rows, a pair detached with a marker and one detached with none, each over its own hub copy because they detach the pair.
  The ImpactSummary says the branch read changes for both of its callers.
- **F17** (card 8): a restore error is now a blocked halt.
  `restoreUnderRunLock` is re-signed `(StepResult, bool, error)`.
  It reads the status first and runs no restore when the status is done.
  On a restore error it persists `StateBlocked` at the current row with the reason `ReasonPreconditionUnmet + ": " + err.Error()`, and `Run` and `Step` return the blocked result with a nil error.
  The `ErrRestoreRefused` Create line, the `ErrLockedCheckRefused` Edit line, the two-sentinel wrap and the step-driver sentence are gone.
  `doc.go` now describes the restore halt, and `ReasonPreconditionUnmet` is under **Uses:**.
  The shed test rows are replaced.
  `resumeRestore`'s refusals now read as "returns an error" in both the Intent and the loomcli test rows.
- **F18** (card 7): `Finalize.mergeUnlocked` moved from **Uses:** to **Edit:**.
  The Join paragraph adds the `landed` skip, read at the start and again after `parentMergeTip`, so `joinQueue` keeps `landed` and `actOnOutcome` takes the held path.
  The rewritten-file row now starts a fresh `Call` and asserts an unchanged task head and no resolver.
  A tier0 row is added for a backstop that sets `landed` during the tip read.
- **F19** (card 4): `DetachMarkerPath(l)` now joins under `l.AnchorPath()`.
  `readLocalBranch` and `pushClassified` resolve the location with `lymcwd.ResolveWorktree` before they read the marker, and a records or Bolt path reads no marker.
  The `readLocalBranch` bullet is reworded to match.
  `TestCheckoutDetached` gains a row over the `backend`-anchored pair shape.
- **F20** (card 11): the backstop test is now `plan:internal/fabriccli_test#...`, in a new `anchorqueue_integration_test.go`, tier1.
  `AcquireBranchLockForTest` is created in `export_test.go`.
  `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` is deleted from `package runpusher` and re-created in `package runpusher_test`, in a new `newdeps_conditions_integration_test.go`.
  An "Import cycles" paragraph says why.

From the self-check:
- `00-overview.md`'s detach-marker decision now says the anchor `.lym`.
- Card 7's new Join sentence is scoped to "while its task head is unchanged".
- Card 7's ImpactSummary names the `mergeUnlocked` skip.

`lym loom validate-plan` returns `ok: true` after every change.

## Self-check

- fix-consistency, LOW, the overview's detach-marker decision still named the task worktree's `.lym`: fixed.
- fix-consistency, LOW, card 7's ImpactSummary did not mention the `mergeUnlocked` skip: fixed.
- fix-claims, LOW, card 7's "never merged into the task branch again" claimed too much: fixed, scoped to an unchanged task head.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
