# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-19 10:36 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | darn | landing · Finalize | neve | `B [2]` | 3d<br>48m | farm, gate |
| T17 | **Farm start probe asks a native Linux machine for WSL settings**<br>• farmserve.ProbeMachine runs the swap and interop probes with WSL ways forward on every machine, so lym peer start on native Linux fails its own-user farm server | [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md) | darn | Code-Burler-Review | neve | `B [2]` | 26m<br>26m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Record Septim's kernel release from the real machine** | [`farm-probe-wsl-o-followup-c9700c`](design-farm-probe-wsl-o-followup-c9700c.md) |  | 0m<br>0m | farm |
