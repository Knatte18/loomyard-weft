# P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine

Rendered 2026-12-23 06:45 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 3d · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
Each member task cuts one area the way the fabric engine was cut: rules moved into pure functions with table tests, a shared rig, a few broad flows, and the narrow tests deleted.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Design a proper test cut of the landing, fabric and git packages**<br>• Redoes the reverted test-cut-landing-fabric; the operator reviews the Sketch before anything is built. | [`landing-fabric-cut-redo`](design-landing-fabric-cut-redo.md)<br>[Sketch](decision-landing-fabric-cut-redo.md) |  | 13h<br>12h | testkit, landing, fabric, git |
