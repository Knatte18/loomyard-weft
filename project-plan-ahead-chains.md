# P5 Tapestry chains plan the next task while the one before still builds

Rendered 2026-11-30 07:05 UTC; every age below is as of then.
Under: [Board](README.md).

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-11-28)

A chain of tapestry tasks runs fully in series today, though the plan writer is the slowest row.
Starting the next task's planning before the one before has finished building gains more than parallel batches inside one plan,
which a card-graph study found buys about 1.6x at best (`docs/research/webster/parallel-batches-2026-10-17/report.md`).

## Parts

1. A recipe, `jacquard`, that runs the tapestry rows after Discussion and starts only from a stored decision record.
   Built: the recipe, its start refusal without a stored record, and raddle filing plan-needing parts under it.
2. Plan-ahead on that recipe: a dependent task plans from its dependency's record and plan, parks before building, re-aligns after the dependency lands, then builds.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of** | [`plan-ahead-check`](design-plan-ahead-check.md)<br>[Sketch](decision-plan-ahead-check.md) | darn · solid | starting · Worktree-Create | neve | 17h<br>17h | loom, shed, stencil, fabric, board, report |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip** | [`ahead-await-merge`](design-ahead-await-merge.md)<br>[Sketch](decision-ahead-await-merge.md) | darn · solid | T12 | after T12 | 17h<br>17h | loom, shed, landing, drift, batten, report |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates** | [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)<br>[Sketch](decision-plan-ahead-plan-inputs.md) | darn · light | T13 | after T13 | 17h<br>17h | loom, parsers, quarry, stencil |
| T22 | **A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass** | [`parked-run-state`](design-parked-run-state.md)<br>[Sketch](decision-parked-run-state.md) | darn · solid | T13 | after T13 | 17h<br>17h | shed, landing, fabric, loom, batten |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review** | [`dependency-await-realign`](design-dependency-await-realign.md)<br>[Sketch](decision-dependency-await-realign.md) | darn · solid | T18<br>T22 | after T18, T22 | 17h<br>17h | loom, landing, drift, stencil |
| T24 | **The dobby frees a parked run's slot, session and window, and resumes it before new starts** | [`dobby-parked-runs`](design-dobby-parked-runs.md)<br>[Sketch](decision-dobby-parked-runs.md) | darn · solid | T22<br>T21 | after T22, T21 | 17h<br>17h | dobby, batten, hibernate, heddle |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain** | [`plan-ahead-start`](design-plan-ahead-start.md)<br>[Sketch](decision-plan-ahead-start.md) | darn · light | T23<br>T24 | after T23, T24 | 17h<br>17h | dobby, shed, batten |
