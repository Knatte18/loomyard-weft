# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-24 11:26 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 8d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Find opted-in machines on the local network, and relay between two peers of one machine** | [`peer-lan-and-relay`](design-peer-lan-and-relay.md)<br>[Sketch](decision-peer-lan-and-relay.md) | darn · light | starting · Worktree-Create | neve |  | 21h<br>21h | farm, heddle, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide** | [`farm-hub-one-switch`](design-farm-hub-one-switch.md)<br>[Sketch](decision-farm-hub-one-switch.md) | darn · light | T30 |  |  | 21h<br>21h | gate, farm, config, cwd, docs |
