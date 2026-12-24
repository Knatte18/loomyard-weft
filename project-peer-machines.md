# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-24 09:56 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 8d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Peer services carry every gate run over one proven connection, and a farm serves with swap on** | [`peer-carried-farm-runs`](design-peer-carried-farm-runs.md)<br>[Sketch](decision-peer-carried-farm-runs.md) | darn · light | landing · Finalize | neve | `B [2]` | 19h<br>15h | farm, gate, docs, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **A farm starts and updates its own farm server, and senders stop deploying to it** | [`farm-starts-own-server`](design-farm-starts-own-server.md)<br>[Sketch](decision-farm-starts-own-server.md) | darn · light | T28 |  |  | 19h<br>17h | farm, gate, deploy, docs, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Find opted-in machines on the local network, and relay between two peers of one machine** | [`peer-lan-and-relay`](design-peer-lan-and-relay.md)<br>[Sketch](decision-peer-lan-and-relay.md) | darn · light | T29 |  |  | 19h<br>19h | farm, heddle, docs |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **One switch per hub for farm runs: retire four gate.farm keys, and finish the gate farm guide** | [`farm-hub-one-switch`](design-farm-hub-one-switch.md)<br>[Sketch](decision-farm-hub-one-switch.md) | darn · light | T30 |  |  | 19h<br>19h | gate, farm, config, cwd, docs |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Measure on a real laptop that a farm server under its unit uses no swap** | [`peer-carried-far-followup-6c2500`](design-peer-carried-far-followup-6c2500.md) |  | 12m<br>12m | farm |
| E3 |  | **Drop the unused remote forwarding setting and boot id from the peer setup script** | [`peer-carried-far-followup-cff50d`](design-peer-carried-far-followup-cff50d.md) |  | 12m<br>12m | farm |
