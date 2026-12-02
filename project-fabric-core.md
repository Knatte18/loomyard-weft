# P4 Fabric split into a git-free core, a layout package and a thin git engine

Rendered 2026-12-02 07:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

Groups the entries filed from the Sketch `fabric-git-free-core`: fabric-core-foundation, fabric-core-push-origin, fabric-core-teardown, fabric-core-merge-landing, fabric-core-pull-replay, fabric-core-add-clone, fabric-core-records-guards.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (10)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Engine broad tests, part 1: the shared rig, the lock interleaving tests, the unsupplied-seam test and the add, remove, checkout, detach, cleanup and prune flows** | [`fabric-tests-locks`](design-fabric-tests-locks.md)<br>[Sketch](decision-fabric-tests-locks.md) | darn · light | T17<br>T9 |  |  | 0m<br>0m | fabric, git |
| T3 | `draft` **Engine broad tests, part 2: the remaining flows, the destruction gate table, per-call trace2 directories and the cut to 60 tests** | [`fabric-tests-flows`](design-fabric-tests-flows.md)<br>[Sketch](decision-fabric-tests-flows.md) | darn · solid | T2 |  |  | 0m<br>0m | fabric |
| T6 | `draft` **Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair** | [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md)<br>[Sketch](decision-fabric-git-reads-typed.md) | darn · solid | T3 |  |  | 0m<br>0m | fabric, git |
| T18 | `draft` **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T6 |  |  | 0m<br>0m | fabric |
| T19 | `draft` **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 0m<br>0m | fabric, git |
| T21 | `draft` **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 0m<br>0m | fabric |
| T24 | `draft` **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 0m<br>0m | fabric |
| T27 | `draft` **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 0m<br>0m | fabric |
| T28 | `draft` **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27<br>T9<br>T22 |  |  | 0m<br>0m | fabric, pattern |
| T29 | `draft` **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 0m<br>0m | docs, fabric |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md)<br>[Sketch](decision-fabric-engine-redesign.md) |  | 19h<br>11h | fabric, pattern |
