---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The save is refused in both places as proposed, but the hub-file refusal has its own sentinel, errHubUncarriedCells, instead of wrapping errHubFileLoad. The loader refusal appends a way forward that tells the operator to re-apply the copy in the editor, which is refused again before the file is carried and would revive old off cells after it. The staging copy is still kept."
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
---

# Fixer report, round 1

## Changes

- F1: `FindUncarriedOffCells` in `internal/hubgeom/cellkeys.go`, used by `editOne` and `copyStagedToHub`; `internal/configcli/doc.go` updated.
  The change description now says the editor refuses such a save.
- F2: `--unset` of a cell by an earlier level name the file no longer holds acts on the current name.
  `--set` does the same after the self-check.
- F3: `readFile` joins two names of one cell within a file by `stricterVerdict`; the `LookupAutonomyCells` comment is corrected.
- F4: `ownWritesKeepingCellMarker` in `internal/hubreconcile/walk.go`, used at the three restores after the marker; package doc updated.
  The fact the review left unverified: `lym fabric sync` commits every change under the structural `_lym` pathspec (`fab.Commit(pathspec, …)` in `internal/fabriccli/weft_verbs.go`), so an uncommitted marker is taken in by the next sync and the walk needs no change for it.
- F5: `admitCellWrite` resolves the layer and asks the hub write guard before it reconciles.
- F6: the comment says "a marker".

The other fact the review left unverified, F2's import rule: the mapping sits in `internal/hubgeom`, so `configcli` gains no import.

## Tests and red checks

Each of these failed with its code broken and passes with it restored:

- `TestEditOne`, the off-cell row (F1): the save succeeded and synced.
- `TestDispatchHubWideBoard`, the beam default-layer row (F1): the save was committed.
- `TestDispatchSet`, the unset row (F2): "no key autonomy_cells.queue-move@halts".
- `TestDispatchSet`, the set row (F2): the file held both `queue-move@off` and `queue-move@halts`.
- `TestLookupAutonomyCells` (F3): cancel at on read as `orch`.
- `TestSnapshotConfig_RestoresTheWalksOwnWritesAndKeepsAnotherProcesss` (F4): the marker was removed.

F5 has no new test: a refused write reconciling first loses nothing, and the unit fixtures run no reconcile.

The gate passed with `--guards` and in tier1 on the changed packages.
`--guards` over explicit targets ran no test of the packages the change reaches, since the diff from the merge base does not narrow.

## Self-check

- fix-code-correctness, LOW, a non-string off entry read as changed: fixed as proposed, with no test.
- fix-code-consistency, MEDIUM, change description stale after F1: fixed as proposed.
- fix-code-consistency, LOW, `hubreconcile` package doc stale after F4: fixed as proposed.
- fix-code-consistency, LOW, `--set` by an earlier name reports success and changes nothing: fixed as proposed.
- fix-proposal, LOW, two conflicting ways forward in the hub-file refusal: fixed with my own change (see F1).
- fix-proposal also noted the `--set` case above, outside its lens.

All three lenses reported.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
