# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-22 17:04 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | landing · Finalize | neve | `B [2]` | 3d<br>3d | testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Bench the gate time of the landing, fabric and git packages before and after their test cut**<br>• Run time of the packages test-cut-landing-fabric touched, before and after it landed, on Neve.<br>• `beam: gate_host local` | [`landing-fabric-gate-bench`](design-landing-fabric-gate-bench.md) | darn · research | T16 |  |  | 0m<br>0m | testkit |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Cut the narrow tests and doubled code left in the landing, fabric and git layers**<br>• Removes what the restructuring in test-cut-landing-fabric made removable. | [`landing-fabric-cut`](design-landing-fabric-cut.md) | darn · solid | T16<br>T21<br>T10 |  |  | 10m<br>0m | testkit, landing, fabric, git |
