# Card 11 — reconcile-verdicts

**Create:**
- `plan:internal/fabriccore#WarpBindingFacts` -> `type WarpBindingFacts struct`
- `plan:internal/fabriccore#WarpBindingVerdict` -> `func WarpBindingVerdict(facts WarpBindingFacts) (fabriclayout.WarpBindingOutcome, string)`
- `plan:internal/fabriccore#StaleJunctions` -> `func StaleJunctions(desired, onDisk []string) []string`
- `plan:internal/fabriccore#AfterStaleRemoval` -> `func AfterStaleRemoval(action fabriclayout.ReconcileAction, removed []string) (fabriclayout.ReconcileAction, string)`
- `plan:internal/fabriccore#ReconcileRepairsWiring` -> `func ReconcileRepairsWiring(weftExisted bool, action fabriclayout.ReconcileAction, pairError string) bool`
- `plan:internal/fabriccore#VanishedPair` -> `func VanishedPair(pr fabriclayout.ReconcilePairResult) fabriclayout.ReconcilePairResult`
- `plan:internal/fabriccore_test#TestReconcileVerdicts` -> `func TestReconcileVerdicts(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Topology.Reconcile`
- `internal/fabricengine#reconcileWarpBinding`
- `internal/fabricengine#applyStaleRemoval`
- `internal/fabricengine#markVanishedMidWalk`
- `internal/fabricengine_test#TestReconcile_RecreatesHandDeletedWeftWorktree`

**Delete:**
- `internal/fabricengine_test#TestReconcile_UnboundHubIsReportedNotBackfilled`
- `internal/fabricengine_test#TestReconcile_NoWarpOriginIsSkipped`
- `internal/fabricengine_test#TestReconcile_CorrectJunctionsAreNoOp`

**Uses:**
- `internal/fabricengine/doc.go`

**Intent:** Move the reconcile sweep's verdicts into `internal/fabriccore` (D6, Delivers "reconcile").
The sweep keeps its walk, its per-pair error capture, its repairs through `destroy.go` and `junction.go`, its workspace regeneration and every result field and log line (D4, D5).

- `WarpBindingVerdict` is `reconcileWarpBinding`'s comparison.
  `WarpBindingFacts` holds `Origin` (empty when the code side has no origin remote or the read failed), `Recorded` with `RecordedFound`, and the engine's normalized and transport-identity spellings of both (`normalizeWarpURL`, `warpURLTransportIdentity` stay in `codebinding.go`, which other verbs share).
  No origin is skipped with no detail; no record is skipped with `no warp binding is recorded`; equal normalized spellings are present; otherwise diverged, with today's detail and its transport-only advisory suffix.
- `StaleJunctions` is `applyStaleRemoval`'s set: the names on disk, the scratch link already left out, that the desired set lacks, in on-disk order.
- `AfterStaleRemoval` is the verdict once the removals ran: with none removed the action stays and the detail is empty; otherwise the detail is `stale junction(s) removed: <names>` and `already_healthy` becomes `stale_removed`.
- `ReconcileRepairsWiring` is the loop's `repairWiring`: true for a weft that existed, and for one this pass recreated with no error.
- `VanishedPair` is `markVanishedMidWalk`'s rewrite once the engine has found the pair gone: action `vanished_mid_walk`, today's detail and an empty error.

`Topology.Reconcile`, `reconcileWarpBinding`, `applyStaleRemoval` and `markVanishedMidWalk` keep their reads and effects and ask these functions.

**Tests.**
`TestReconcileVerdicts` (tier0, parallel) has one row per answer of each function, the details compared with today's literals.
It adds about 0.05 seconds to a tier0 run.

Deleted, each asserting a verdict a row now holds over reads another kept test makes:
`TestReconcile_UnboundHubIsReportedNotBackfilled` and `TestReconcile_NoWarpOriginIsSkipped` (the two skipped binding rows; `reconcileWarpBinding` writes nothing on any path, and its origin and record reads stay reached by the kept divergent-record test), and `TestReconcile_CorrectJunctionsAreNoOp` (no stale name on a healthy pair; the healthy pair's reads stay reached by the stale-removal tests).
Kept, each pinning an engine read or an effect on a real hub no row can:
`TestReconcile_DivergentRecordIsLeftUntouched`, the one test that drives the origin remote read, the record read and the normalized spellings into the binding verdict;
`TestReconcile_RefusedStaleRemovalReportsNothing`, the one test of a removal `destroy.go` refuses, whose junction keeps its exclude entry and is not counted;
the recreated weft worktree, the missing records repository named, the reserved hub name never removed, the user's symlink kept, the empty marker refused, the markerless wefts' markers recorded, the vanished pair reported, the scratch link, and `TestUnwire_LeavesWarpBindingInPlace`.
`TestReconcile_RecreatesHandDeletedWeftWorktree` also asserts the reconcile's printed mutation entries as a literal list written against today's code, so the move leaves them unchanged (D4, D5).

**ImpactSummary:** the reconcile sweep asks five new core judges; its one caller, `fabriccli`'s reconcile verb, sees no change, and three tier1 tests whose verdict the core table holds go.

**Commit:** 11: fabric: move the reconcile sweep's verdicts into the core
