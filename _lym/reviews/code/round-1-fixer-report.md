---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "checkTaskSetting runs in HubDefaultSettings, where the Refused field is set, rather than in MoveHubDefaultsToPrime, so the move, the drop and the line read one answer. The way forward unsets the board key before it sets the prime's, since a config write is refused while it only changes which refused value the load fails on."
  - id: F2
    disposition: fixed-differently
    reason: "As proposed, the move defers on a dirty prime beam.yaml (read through the new Fabric.RecordsFileUncommitted, which also sees untracked files). It also leaves the build stamp stale, since a written stamp would put off the next walk to the next build, and a failed move commit now unstages its file through the new Fabric.UnstageRecords."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence says whatever build a machine runs, but an older build still reads the hub default until its Bolt checkout holds the drop. The Merge danger section says that instead."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The appended Rule sentence says the walk step handles the settings rather than that they move, since a setting can also be dropped, kept or deferred."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## What changed

- **F1, F8.** A value its key does not take, an envsource marker included, stays in the hub's default `beam.yaml`, and its notice line gives the way forward. F8 takes the review's second option (keep and flag).
  Read for F1's unverified fact: not needed, since a refused value is never written.
- **F2.** An uncommitted, staged or untracked prime `beam.yaml` defers the move.
  Read for the unverified method: `Fabric.DirtyPaths` omits untracked files, so the check uses the new `Fabric.RecordsFileUncommitted`.
- **F4.** `_lym/landing/summary.md` Merge danger rewritten, and its What changes, Design decisions and Tests sections updated for the new behaviour. `lym loom validate-description` passed after the last edit.
- **F5.** `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` (mid-merge, uncommitted edit, untracked file, rejected commit) and `TestEnsure_ABoardWriteThatFailsAfterTheMoveKeepsTheValueInBothFiles`.
  Read for the unverified hook: `EnsureFailingAfterHubWideWrite` already exists in `export_test.go`.
- **F6, F10.** A default-layer `--set` naming a per-task key is refused whatever the file holds; the editor path keeps the before/after comparison. Three `TestDispatchLayers` rows added.
  Read for F10's unverified fact: `setPairs` closes over the pairs, so the set keys are passed to `setModule` beside the write.
- **F7.** Rule line and per-task section of `pattern/PATTERN-config-layers.md`.
- **F9.** The prime-sets-it notice line holds for an earlier move too.
- **F11.** `TestHubDefaultSettings_RefusesAFileThatDoesNotParse`.

Commits: `114931553`, `feb71d0c6`, the self-check follow-up `e228b7705`, and the comment-wrap repair on top of them.

### Gate findings

The gate refused the round's comment lines that wrapped mid-sentence, in `hubdefaults.go`, `hubreconcile/doc.go`, `walk.go` and `ensure_integration_test.go`.
Each named comment is rewritten as one sentence per line; no code changed.

The verify command then failed on two guards, repaired in a further commit:

- `TestGitrepoBoundary_PinnedRunCallSites`: `UnstagePaths` is added to the pinned run-bound methods, with a `Loosened-Check` trailer.
  Red check: with its `runChecked` call removed, the guard failed with the method pinned but no longer run-bound.
- `TestEnforcement_FabricVocabulary`: `beamdefaults.go` no longer names a side constant.
  The uncommitted check is the new `Fabric.RecordsFileUncommitted`, which the F2 rows of `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` reach.

### Red checks

Each run through `lym gate test` with the named code broken, then restored.

- `TestMoveHubDefaultsToPrime`: with `Refused` forced false, the quoted-boolean, number and marker rows failed; with the move skipped, the unset, `full`, empty `window_placement` and local-file rows failed; with the marker wording disabled, the marker row failed.
- `TestHubDefaultSettings_RefusesAFileThatDoesNotParse`: both rows failed with the `Layers` error swallowed.
- `TestDispatchLayers`: with the editor comparison disabled and every set refused, the editor-keep, other-key and `max_runs` rows failed; with the set refusal disabled, the same-value and refused-`--set` rows failed.
- `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`: with the merge check, the dirty check and the restore disabled, all four rows failed; with the unstage disabled, the rejected-commit row failed.
- `TestEnsure_ABoardWriteThatFailsAfterTheMoveKeepsTheValueInBothFiles`: failed with the prime commit skipped.
- `TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps`: failed with the refused-only return dropping its lines.

Gate runs: tiers 0 and 1 over `dobbyengine`, `hubreconcile`, `configcli`, `gitrepo` and `fabricengine` after the self-check, over `dobbyengine` and `hubreconcile` after the comment-wrap repair, and over those five with `cmd/lym` and `lymcwd` after the guard repair, no failures.

## Self-check

All four lenses reported.

- fix-code-correctness, BLOCKING, failed commit leaves the file staged and defers for good: fixed.
- fix-code-correctness, MEDIUM, refused-value way forward fails with two refused values: fixed-differently (unset every kept key in one call first, then set).
- fix-consistency, LOW, `walkHub` doc omits the deferred skip: fixed.
- fix-consistency, LOW, `reconcileHubWide` doc says every setting moves: fixed.
- fix-consistency, LOW, PATTERN per-task section and Rule sentence contradict the kept value: fixed.
- fix-consistency, LOW, `hubdefaults_test.go` header omits the kept value: fixed.
- fix-consistency, LOW, notice preamble says everything was carried across: fixed (preamble in `reinterpret.go`).
- fix-consistency, remark outside its lens, `Moves` exported with no outside caller: fixed (unexported).
- fix-proposal, BLOCKING, failed commit leaves the file staged: fixed (same as the first line).
- fix-proposal, MEDIUM, way forward with two refused values: fixed-differently (same as the second line).
- fix-proposal, LOW, marker line calls a marker a value the key does not take: fixed.
- fix-affected-set, LOW, stale `walk.go` docs: fixed.
- fix-affected-set, LOW, PATTERN per-task section: fixed.
- fix-affected-set, LOW, no test reaches the refused-only path through `Ensure`: fixed.

## Disputed

## Deferred

## Rulings
