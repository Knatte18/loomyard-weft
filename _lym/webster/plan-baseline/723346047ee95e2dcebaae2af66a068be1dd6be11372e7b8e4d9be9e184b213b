# Card 11 — reconcile-verdicts

**Create:**
- `plan:internal/fabriccore#WarpBindingFacts` -> `type WarpBindingFacts struct`
- `plan:internal/fabriccore#WarpBindingVerdict` -> `func WarpBindingVerdict(facts WarpBindingFacts) (fabriclayout.WarpBindingOutcome, string)`
- `plan:internal/fabriccore#StaleJunctions` -> `func StaleJunctions(desired, onDisk []string) []string`
- `plan:internal/fabriccore#AfterStaleRemoval` -> `func AfterStaleRemoval(action fabriclayout.ReconcileAction, removed []string) (fabriclayout.ReconcileAction, string)`
- `plan:internal/fabriccore#ReconcileRepairsWiring` -> `func ReconcileRepairsWiring(weftExisted bool, action fabriclayout.ReconcileAction, pairError string) bool`
- `plan:internal/fabriccore#VanishedPair` -> `func VanishedPair(pr fabriclayout.ReconcilePairResult) fabriclayout.ReconcilePairResult`
- `plan:internal/fabriccore#ReconcilePairFacts` -> `type ReconcilePairFacts struct`
- `plan:internal/fabriccore#ReconcileSweepFacts` -> `type ReconcileSweepFacts struct`
- `plan:internal/fabriccore#FieldSweepWorktrees` -> `const FieldSweepWorktrees Field = "sweep_worktrees"`
- `plan:internal/fabriccore#FieldSweepPair` -> `const FieldSweepPair Field = "sweep_pair"`
- `plan:internal/fabriccore#FieldSweepVanished` -> `const FieldSweepVanished Field = "sweep_vanished"`
- `plan:internal/fabriccore#FieldSweepRaw` -> `const FieldSweepRaw Field = "sweep_raw"`
- `plan:internal/fabriccore#FieldSweepMarker` -> `const FieldSweepMarker Field = "sweep_marker"`
- `plan:internal/fabriccore#FieldSweepTreeAnchor` -> `const FieldSweepTreeAnchor Field = "sweep_tree_anchor"`
- `plan:internal/fabriccore#FieldSweepJunctions` -> `const FieldSweepJunctions Field = "sweep_junctions"`
- `plan:internal/fabriccore#FieldWarpBinding` -> `const FieldWarpBinding Field = "warp_binding"`
- `plan:internal/fabriccore#ActionWeftBranchResolve` -> `const ActionWeftBranchResolve ActionKind = "weft_branch_resolve"`
- `plan:internal/fabriccore#ActionWorktreePrune` -> `const ActionWorktreePrune ActionKind = "worktree_prune"`
- `plan:internal/fabriccore#ActionDormantWeftCreate` -> `const ActionDormantWeftCreate ActionKind = "dormant_weft_create"`
- `plan:internal/fabriccore#ActionLockDirRestore` -> `const ActionLockDirRestore ActionKind = "lock_dir_restore"`
- `plan:internal/fabriccore#ActionAnchorMarkerCommit` -> `const ActionAnchorMarkerCommit ActionKind = "anchor_marker_commit"`
- `plan:internal/fabriccore#ActionPairPushSpawn` -> `const ActionPairPushSpawn ActionKind = "pair_push_spawn"`
- `plan:internal/fabriccore#ActionJunctionWire` -> `const ActionJunctionWire ActionKind = "junction_wire"`
- `plan:internal/fabriccore#ActionScratchLink` -> `const ActionScratchLink ActionKind = "scratch_link"`
- `plan:internal/fabriccore#ActionJunctionRemove` -> `const ActionJunctionRemove ActionKind = "junction_remove"`
- `plan:internal/fabriccore#ReconcileSweepRule` -> `func ReconcileSweepRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#ReconcileSweepVerdict` -> `func ReconcileSweepVerdict(snapshot Snapshot) fabriclayout.ReconcileResult`
- `plan:internal/fabriccore_test#TestReconcileVerdicts` -> `func TestReconcileVerdicts(t *testing.T)`
- `plan:internal/fabriccore_test#TestReconcileSweepFlow` -> `func TestReconcileSweepFlow(t *testing.T)`
- `plan:internal/fabricengine#Topology.runReconcile` -> `func (t *Topology) runReconcile(rec *Mutations, l *lymcwd.Location) (fabriccore.Snapshot, fabriclayout.ReconcileResult, error)`
- `plan:internal/fabricengine#ReconcileSnapshotForTest` -> `func ReconcileSnapshotForTest(t *Topology, l *lymcwd.Location) (fabriccore.Snapshot, fabriclayout.ReconcileResult, error)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Topology.Reconcile`
- `internal/fabricengine#reconcileWarpBinding`
- `internal/fabricengine#applyStaleRemoval`
- `internal/fabricengine#markVanishedMidWalk`
- `internal/fabricengine#Topology.reconcileMissingWeft`
- `internal/fabricengine#Topology.repairPairWiring`
- `internal/fabricengine#settleWeftMarker`
- `internal/fabricengine#restoreWeftLockDir`
- `internal/fabricengine_test#TestReconcile_RecreatesHandDeletedWeftWorktree`

**Delete:**
- `internal/fabricengine_test#TestReconcile_UnboundHubIsReportedNotBackfilled`
- `internal/fabricengine_test#TestReconcile_NoWarpOriginIsSkipped`
- `internal/fabricengine_test#TestReconcile_CorrectJunctionsAreNoOp`

**Uses:**
- `internal/fabriccore#ActionWorktreeAdd`
- `internal/fabriccore#ActionRefDelete`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#resolveWeftBranch`
- `internal/fabricengine#removeWarpJunction`
- `internal/fabricengine#wireJunctionSet`
- `internal/fabricengine#wireScratchLink`
- `internal/fabricengine/doc.go`

**Intent:** Run the reconcile sweep as a core flow through `runRule` (D2, D3, D6, Delivers "reconcile", the parent's added entry "Plan keeps D2 and D3 rule shape for every verb").
The sweep keeps its walk order, its per-pair error capture, its repairs through `destroy.go` and `junction.go`, its workspace regeneration and every result field, detail text and log line (D4, D5).

**Rules the flow calls.**
- `WarpBindingVerdict` is `reconcileWarpBinding`'s comparison.
  `WarpBindingFacts` holds `Origin` (empty when the code side has no origin remote or the read failed), `Recorded` with `RecordedFound`, and the engine's normalized and transport-identity spellings of both (`normalizeWarpURL`, `warpURLTransportIdentity` stay in `codebinding.go`, which other verbs share).
  No origin is skipped with no detail; no record is skipped with `no warp binding is recorded`; equal normalized spellings are present; otherwise diverged, with today's detail and its transport-only advisory suffix.
- `StaleJunctions` is `applyStaleRemoval`'s set: the names on disk, the scratch link already left out, that the desired set lacks, in on-disk order.
- `AfterStaleRemoval` is the verdict once the removals ran: with none removed the action stays and the detail is empty; otherwise the detail is `stale junction(s) removed: <names>` and `already_healthy` becomes `stale_removed`.
- `ReconcileRepairsWiring` is the loop's `repairWiring`: true for a weft that existed, and for one this pass recreated with no error.
- `VanishedPair` is `markVanishedMidWalk`'s rewrite once the engine has found the pair gone: action `vanished_mid_walk`, today's detail and an empty error.

**The flow.** `ReconcileSweepFacts`, the snapshot's new `Sweep` field, holds the worktree list, the index of the pair being walked, a `ReconcilePairFacts` per pair walked so far and the warp binding's facts.
A `ReconcilePairFacts` holds what each field reads of one pair, with a flag per read, and what its runners kept: the warp and weft paths, the pair's layout, whether its weft worktree exists, its branch, its move record, the weft branch's resolution, whether the warp worktree is raw, the anchor marker and its location, the tree's anchor, the junction health with its reason, the wired names, the on-disk junction names, and whether the pair vanished.
The sweep takes no lock, as today.
`ReconcileSweepRule`:

1. With no phase read, it asks `PhasePreLock` for `FieldSweepWorktrees`, `List` of the code worktree; its error is returned as today's `list worktrees: <err>`.
2. For each pair in list order it asks `FieldSweepPair`: whether the warp directory stands, then its layout, whether the weft worktree is a directory, the warp branch, and, for a weft that exists, its move record (`MoveInProgress`).
   A gone directory, an unresolvable layout or an unreadable branch fails the pair with today's text and asks `FieldSweepVanished`, the stat and the worktree registration `markVanishedMidWalk` reads; a vanished pair takes `VanishedPair`.
3. A missing weft whose weft repository is gone fails the pair with today's text.
   Otherwise it lists `ActionWeftBranchResolve`, whose runner is `resolveWeftBranch` with `readOriginOnce`, keeping whether the branch exists and whether it came from origin, so the list ends there (D3).
   A branch that exists lists `ActionWorktreePrune`, the weft repository's bookkeeping prune, whose failure is ignored as today, then `ActionWorktreeAdd` (`Store` the records store, `Path` the weft, `Ref` the branch), whose runner is `adoptWeftWorktree`.
   A failed adopt of a branch taken from origin lists `ActionRefDelete` (`Store` the records store, `Ref` the branch), whose runner is `deleteAdoptedWeftBranch` through `destroy.go`, logging a refusal or failure as today.
   A branch that does not exist asks `FieldSweepRaw`; a raw warp lists `ActionDormantWeftCreate`, `createDormantWeftForRawWarp`, and any other pair is reported unmanaged with today's detail.
4. For a weft that existed and no move record, it lists `ActionLockDirRestore`, `restoreWeftLockDir`'s create of a missing lock directory, which the runner skips with nothing recorded when the directory stands.
   A standing move record fails the pair with its way forward and wires nothing.
5. When `ReconcileRepairsWiring` holds, it asks `FieldSweepMarker`: the pair's location, the empty own marker's refusal and the committed marker.
   A marker that cannot be read or is empty fails the pair.
   No committed marker asks `FieldSweepTreeAnchor`, the wired names and `treeAnchor`, then lists `ActionAnchorMarkerCommit` (`Path` the weft, `Message` today's `fabric reconcile: record anchor <anchor>`), asks `FieldSweepMarker` again for the migrated location, and lists `ActionPairPushSpawn`, `SpawnPairPush`, whose failure is a detail note, never an error.
6. It asks `FieldSweepJunctions`: `checkJunctionHealth`'s answer and the wired names alone.
   An unhealthy set lists `ActionJunctionWire`, `wireJunctionSet`; then `ActionScratchLink`, `wireScratchLink`, whose note never touches the action or the error.
   Once those have run, whatever their outcome, it asks `FieldSweepJunctions` a second time, for the desired names and the on-disk names with the scratch link left out, as `applyStaleRemoval` reads them after the wire today.
   The order matters: `scanOnDiskJunctionNames` lists the anchored directory, which `fslink.CreateDirLink` creates as the link's parent.
   From that second read it lists one `ActionJunctionRemove` per name `StaleJunctions` returns, `removeWarpJunction` through `destroy.go` followed by the exclude strip, which runs only after a removal that succeeded, as today.
   A refused or failed removal is logged and not counted, and a failed action of this step ends no other step of the pair (D3: the rule lists the rest again).
   A desired-names or scan failure of the second read skips the stale removal with today's note.
7. A pair that ends with an error asks `FieldSweepVanished`, as today's re-check after a repair, and a vanished pair takes `VanishedPair`.
8. After the last pair it asks `FieldWarpBinding`, the origin remote's URL and the recorded binding, and the flow is done.

`ReconcileSweepVerdict` returns the `ReconcileResult`: each pair's action, detail and error in today's words, `AfterStaleRemoval`'s verdict over the removals that ran, and `WarpBindingVerdict`'s outcome and detail.
`Topology.runReconcile` drives the rule and returns the snapshot it ended on beside the result; `Topology.Reconcile` calls it, keeping its signature and doc comment, then runs `regenerateAfterVerb` as today.
`reconcileMissingWeft`, `repairPairWiring`, `settleWeftMarker`, `restoreWeftLockDir`, `applyStaleRemoval`, `markVanishedMidWalk` and `reconcileWarpBinding` become the flow's readers and runners.
`ReconcileSnapshotForTest`, in `export_test.go`, returns what `runReconcile` returns.

**Tests.**
`TestReconcileVerdicts` (tier0, parallel) has one row per answer of each rule the flow calls, the details compared with today's literals.
`TestReconcileSweepFlow` (tier0, parallel) walks `ReconcileSweepRule` through `checkFlow`:
the worktrees asked first; a pair's facts asked next; a gone pair asking the vanished read; a missing weft's branch resolve listed, then the prune and the add, an adopt failed from origin listing the branch delete, a raw warp's dormant create, an unmanaged pair;
the lock directory restore; a move record wiring nothing; the marker asked, the tree anchor and the marker commit, the push spawn;
the junction health asked, the wire and the scratch link listed, the on-disk names asked after them whatever their outcome, and each stale removal listed from that second read; a failed removal still listing the next; an errored pair asking the vanished read; the binding asked last; and the verdict of each pair's outcome.
Together they add about 0.1 seconds to a tier0 run.

Deleted, each asserting a verdict a row now holds over reads another kept test makes:
`TestReconcile_UnboundHubIsReportedNotBackfilled` and `TestReconcile_NoWarpOriginIsSkipped` (the two skipped binding rows; the binding read writes nothing on any path, and its origin and record reads stay reached by the kept divergent-record test), and `TestReconcile_CorrectJunctionsAreNoOp` (no stale name on a healthy pair; the healthy pair's reads stay reached by the stale-removal tests).
Kept, each pinning an engine read or an effect on a real hub no row can:
`TestReconcile_DivergentRecordIsLeftUntouched`, the one test that drives the origin remote read, the record read and the normalized spellings into the binding verdict;
`TestReconcile_RefusedStaleRemovalReportsNothing`, the one test of a removal `destroy.go` refuses, whose junction keeps its exclude entry and is not counted;
the recreated weft worktree, the missing records repository named, the reserved hub name never removed, the user's symlink kept, the empty marker refused, the markerless wefts' markers recorded, the vanished pair reported, the scratch link, and `TestUnwire_LeavesWarpBindingInPlace`.
`TestReconcile_RecreatesHandDeletedWeftWorktree` is the flow's seam test (D6): it runs through `ReconcileSnapshotForTest` and asserts the phase read, the pair's facts read on the real hub (no weft worktree, the branch, the junction health), and the branch resolve, the add and the junction wire run in that order.
It also asserts the reconcile's printed mutation entries as a literal list written against today's code, so the move leaves them unchanged (D4, D5).

`internal/fabriccore/doc.go` gains a paragraph: the reconcile sweep's flow walks each pair, recreates or adopts a missing weft, records a missing anchor marker, rewires a broken junction set and removes the stale junctions, then compares the warp binding.

**ImpactSummary:** the reconcile sweep runs as a core flow over the rules it calls, with new fields and action kinds; its one caller, `fabriccli`'s reconcile verb, sees no change, three tier1 tests whose verdict the core table holds go, and one gains the flow's snapshot assertions.

**Commit:** 11: fabric: run the reconcile sweep as a core flow
