# Move fabricengine's remaining rules into fabriccore

`internal/fabricengine` still made a handful of choices from state it had read, against the rule that every fabric decision lives in `internal/fabriccore` as a pure function over read facts.
This change moves each of them into the core as a table-tested rule.
The engine now reads the facts, asks the core, and runs what it answers.

## What moved

| Engine site | Core rule |
|---|---|
| `originTargets` (`originreconcile.go`) | `ChooseOriginTargets` and `TrackedOriginTargets` choose the branches a reconcile judges from the two worktree lists, the detach markers, the records siblings and the run's recorded parent. The engine's `originTarget` struct is replaced by `fabriccore.OriginTarget`. |
| `weftPathspecFilter`'s keep-or-drop (`recordsgit.go`) | `PlainPathspecEntries` names the entries whose match is read; `FilterWeftPathspec` keeps the magic and matched ones. |
| `namesWiredInSiblingWorktrees` (`junction.go`), `scratchLinkedInSibling` (`scratchlink.go`) | `NamesWiredInSiblings` and `ScratchHeldBySibling` over a `SiblingCensus` of each sibling's anchor, links and `.scratch` entry. |
| `seedPushOutcomeUnknown`, `withdrawUnansweredSeedPush` (`destroy.go`) | `SeedPushMayHaveLanded` over the push error's facts; `JudgeUnansweredSeedPush` steps through list, withdraw, keep or roll back, and words every error. |
| `settleWeftMarker` (`reconcile.go`) | The sweep reads the marker facts in one field and the post-record layout in a new `FieldSweepMigrated`; `settleReconcileMarker` judges them, including a new `CommittedMarkerError`. |
| `reconcileWarpBinding` (`reconcile.go`) | `WarpBindingVerdict` now takes the raw origin URL, its read error and the recorded binding, and normalizes them itself. |
| `checkJunctionHealth` (`reconcile.go`) | `JudgeWarpJunctions` gives the healthy flag and the `warp …` reason. |
| `siblingDirtOutsideRecords` (`remove.go`) | `SiblingDirtPathspec` scopes the dirt that refuses a removal. |
| `branchStopWayForward` (`originreconcile.go`) | `BranchStopReads` says whether the step needs the verb directories and the blank-marker refusal; `BranchStopWayForward` now returns a set move way forward, or nothing, for a branch that does not stop. |

The refusal of a run-scoped reconcile whose pair worktree is not registered is now a `fabriccore.Refusal`.
It keeps its reason text, `origin reconcile of run <slug>: no pair worktree <path>`, and gains a way forward.

## Design decisions

- The engine's git commands may differ where a rule now takes all its facts at once.
  The sweep's marker read runs the committed-marker read even when the working-tree marker is blank, and the sibling census reads each sibling's links whatever its anchor.
  The core keeps the old precedence: a blank-marker refusal still wins over a failed committed-marker read, and a sibling at another anchor still keeps no line.
- The read of the post-record layout gets its own field, `FieldSweepMigrated`, instead of a second read of `FieldSweepMarker`.
  That way the engine never chooses which read a field means.
- The engine still skips the status read of a records worktree that is absent, since there is no status to read.
  The pathspec that read uses, and the refusal it feeds, are the core's.
- For a board push that met another clone's board, the core returns the wording and a `LeaseLost` flag.
  The engine wraps that error in `gitrepo.ErrLeaseRejected`, which the core cannot import, so callers still match the sentinel and the rendered text is unchanged.
- `SamePath` moved to the core with the origin-target rule; the engine's two other callers now use it.
- No exported engine symbol changed.
  No engine test was added or changed: every new rule is covered by offline table rows in `internal/fabriccore`.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
