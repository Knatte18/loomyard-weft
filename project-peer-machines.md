# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-16 07:03 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 15h · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Peers approved on both sides: the peer record, offer tokens, hub peer lists and the server's per-peer policy** | [`peer-link-core`](design-peer-link-core.md)<br>[Sketch](decision-peer-link-core.md) | arras · solid | halted · Weave · Weaver | neve | `A [1]` | 15h<br>15h | farm, gate, cwd, process |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Own-user farm server: subordinate ids, a home mask and per-peer directories** | [`peer-own-user-runner`](design-peer-own-user-runner.md)<br>[Sketch](decision-peer-own-user-runner.md) | darn · light | T6 |  |  | 15h<br>15h | farm, cwd |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Peer logins over SSH: lym farm entry, the peer setup script, the lym peer link relay and one listener connection per peer** | [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md)<br>[Sketch](decision-peer-ssh-entry-link.md) | arras · solid | T7 |  |  | 15h<br>15h | farm, gate, testkit, pattern |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Placement across connected peers, and keep-off by language row** | [`peer-placement-keep-off`](design-peer-placement-keep-off.md)<br>[Sketch](decision-peer-placement-keep-off.md) | darn · light | T8 |  |  | 15h<br>15h | farm, gate, process |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs** | [`peer-watch-release-docs`](design-peer-watch-release-docs.md)<br>[Sketch](decision-peer-watch-release-docs.md) | darn · light | T9 |  |  | 15h<br>15h | farm, cwd, docs, heddle |
