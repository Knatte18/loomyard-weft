# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-23 08:16 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 7d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Peer to peer gate runs with one opt-in per machine, over Tailscale or SSH on the LAN**<br>• Opted-in machines find each other and exchange gate runs by role, with no approval per pair | [`peer-one-opt-in`](design-peer-one-opt-in.md)<br>[Sketch](decision-peer-one-opt-in.md) | motif | Discussion-Bouncer | neve | `A [1]` | 15h<br>57m | farm, gate |
