# P3 Neve and Septim run full auto overnight with no one watching

Rendered 2026-12-18 08:36 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 22h · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | Darn-Write | neve | `A [1]` | 1d<br>22h | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |
| T34 | **The caller pushes a new lym to its farm over SSH, checks it, and swaps back when it fails**<br>• A deploy copies the verified lym to the farm through a login path that runs no lym, starts the server, checks it serves, and restores the previous lym when it does not | [`farm-release-swap-back`](design-farm-release-swap-back.md) | darn · solid | landing · Finalize | neve | `A [1]` | 23h<br>17h | farm, deploy, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **Resume a StopFailure usage-limit stall at the limit's reset** | [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md) | darn · solid |  | 1 |  | 23h<br>22h | shuttle, claude |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T34 |  |  | 1d<br>22h | farm, gate, config |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 1d<br>22h | board, dobby, batten, pattern, docs |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 1d<br>22h | farm, cwd, docs |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T10<br>T24 |  |  | 1d<br>22h | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 1d<br>22h | farm, docs, heddle, pattern |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 1d<br>22h | dobby, board, orch, stencil, heddle, pattern, docs |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 1d<br>17h | farm, deploy |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 1d<br>22h | dobby, orch, tender, hibernate |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 1d<br>22h | dobby, claude |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | `draft` **Keep a farm's running release the caller does not hold** | [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md) | darn · solid |  |  |  | 21m<br>21m | farm, deploy |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 23h<br>17h | farm |
