# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-23 07:17 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Design a proper test cut of the landing, fabric and git packages**<br>• Redoes the reverted test-cut-landing-fabric; the operator reviews the Sketch before anything is built. | [`landing-fabric-cut-redo`](design-landing-fabric-cut-redo.md)<br>[Sketch](decision-landing-fabric-cut-redo.md) | raddle | starting · Worktree-Create | neve |  | 14h<br>0m | testkit, landing, fabric, git |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Measure what the cut test suites no longer catch, with small faults put in on purpose**<br>• 60 small faults in the shed, webster and loom packages, run against the tests before and after each cut | [`test-cut-fault-study`](design-test-cut-fault-study.md) | darn · research |  |  |  | 2m<br>2m | testkit |
