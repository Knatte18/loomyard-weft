# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-19 10:10 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>22m | farm, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Farm start probe asks a native Linux machine for WSL settings**<br>• farmserve.ProbeMachine runs the swap and interop probes with WSL ways forward on every machine, so lym peer start on native Linux fails its own-user farm server | [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md) | darn |  |  |  | 0m<br>0m | farm |
