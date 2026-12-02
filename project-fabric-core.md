# P4 Fabric split into a git-free core, a layout package and a thin git engine

Rendered 2026-12-02 07:21 UTC; every age below is as of then.
Under: [Board](README.md).

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

Groups the entries filed from the Sketch `fabric-git-free-core`: fabric-core-foundation, fabric-core-push-origin, fabric-core-teardown, fabric-core-merge-landing, fabric-core-pull-replay, fabric-core-add-clone, fabric-core-records-guards.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md)<br>[Sketch](decision-fabric-engine-redesign.md) | raddle | starting · Worktree-Create | neve |  | 19h<br>11h | fabric, pattern |
