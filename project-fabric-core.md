# P4 Fabric split into a git-free core, a layout package and a thin git engine

Rendered 2026-11-30 06:54 UTC; every age below is as of then.
Under: [Board](README.md).

[`fabric-core`](design-fabric-core.md) · Age 3d · Owner `neve`

Groups the entries filed from the Sketch `fabric-git-free-core`: fabric-core-foundation, fabric-core-push-origin, fabric-core-teardown, fabric-core-merge-landing, fabric-core-pull-replay, fabric-core-add-clone, fabric-core-records-guards.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | starting · Worktree-Create | neve | 3d<br>18h | fabric, testkit, shed, stencil, board, heddle |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 | after T26 | 3d<br>20h | fabric, testkit, ide, batten, heddle, reconcile, shed |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 | after T27 | 3d<br>20h | fabric, testkit, pattern, docs |
