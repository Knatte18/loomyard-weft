# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-18 21:28 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Creel machine mail over a peer link without Slack** | [`creel-machine-ma-followup-2b2ddd`](design-creel-machine-ma-followup-2b2ddd.md)<br>[Sketch](decision-creel-machine-ma-followup-2b2ddd.md) | raddle | Raddle-File | neve | `A [1]` | 1h<br>5m | creel, farm |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Creel machine mail passes the send gate over a mail-carrying peer link without Slack** | [`creel-machine-mail-link-gate`](design-creel-machine-mail-link-gate.md)<br>[Sketch](decision-creel-machine-mail-link-gate.md) | darn · light |  | 1 |  | 0m<br>0m | creel, slack, farm, testkit, pattern |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) |  | 2d<br>2h | farm, gate |
