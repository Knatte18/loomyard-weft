# P4 Fabric split into a git-free core, a layout package and a thin git engine

Rendered 2026-12-01 17:07 UTC; every age below is as of then.
Under: [Board](README.md).

[`fabric-core`](design-fabric-core.md) · Age 4d · Owner `neve`

Groups the entries filed from the Sketch `fabric-git-free-core`: fabric-core-foundation, fabric-core-push-origin, fabric-core-teardown, fabric-core-merge-landing, fabric-core-pull-replay, fabric-core-add-clone, fabric-core-records-guards.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Collapse fabricengine scenario tests to one per action kind and flow shape** | [`fabric-engine-tests-collapse`](design-fabric-engine-tests-collapse.md) | darn | halted · Code-Bouncer | neve | 2h<br>2h | fabric, testkit, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md) | motif | T6 |  | 5h<br>2h | fabric |

## Enhancements (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E9 |  | **Move fabricengine rules into fabriccore rows, then cut their engine tests** | [`fabric-rules-into-core`](design-fabric-rules-into-core.md) | T6 | 0m<br>0m | fabric, testkit |
