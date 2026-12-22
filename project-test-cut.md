# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-22 17:11 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Bench the gate time of the landing, fabric and git packages before and after their test cut**<br>• Run time of the packages test-cut-landing-fabric touched, before and after it landed, on Neve.<br>• `beam: gate_host local` | [`landing-fabric-gate-bench`](design-landing-fabric-gate-bench.md) | darn · research | Darn-Write | neve | `B [2]` | 6m<br>6m | testkit |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Revert the landing, fabric and git test cut**<br>• Takes commit 77ef2fb2f back out of main, before the work is redone.<br>• `beam: gate_host local` | [`revert-landing-fabric-cut`](design-revert-landing-fabric-cut.md) | darn · light |  | 1 |  | 0m<br>0m | testkit, landing, fabric, git |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | `draft` **Design a proper test cut of the landing, fabric and git packages**<br>• Redoes the reverted test-cut-landing-fabric; the operator reviews the Sketch before anything is built.<br>• `beam: gate_host local` | [`landing-fabric-cut-redo`](design-landing-fabric-cut-redo.md) | motif · solid | T7 |  |  | 0m<br>0m | testkit, landing, fabric, git |
