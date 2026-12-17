# P3 Neve and Septim run full auto overnight with no one watching

Rendered 2026-12-17 10:14 UTC; every age below is as of then.
Under: [Board](README.md).

`unattended-nights` · Age 18m · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | Darn-Write | neve | `B [2]` | 15h<br>18m | shed |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **A drift config left holding {skip_file} halts Preflight after a reinterpretation**<br>• The repair is a hub-wide write only the hub prime or a sandbox writer can make | [`drift-config-stale-reinterpret`](design-drift-config-stale-reinterpret.md) | darn · light |  | 1 |  | 3h<br>17m | drift, reconcile, config |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run machinery runs at every level, and the orch settles a run's stops as one rule** | [`run-machinery-core`](design-run-machinery-core.md)<br>[Sketch](decision-run-machinery-core.md) | darn · light | T6 |  |  | 2h<br>18m | dobby, arbiter, shed, orch, loom, shuttle, stencil, pattern, docs |
| T14 | **The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts** | [`lymnet-farm-layer`](design-lymnet-farm-layer.md)<br>[Sketch](decision-lymnet-farm-layer.md) | arras · solid | T11 |  |  | 14h<br>18m | farm, gate, testkit, pattern |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off** | [`autonomy-two-levels`](design-autonomy-two-levels.md)<br>[Sketch](decision-autonomy-two-levels.md) | darn · light | T4<br>T21 |  |  | 2h<br>17m | dobby, reconcile, config, drift, loom, profiles, fabric, board, reed, shed, arbiter, orch, heddle, pattern, docs |
| T15 | **The farm's slots come from the approved caps alone, and gate.farm.slots leaves through the move table** | [`farm-slots-from-approval`](design-farm-slots-from-approval.md)<br>[Sketch](decision-farm-slots-from-approval.md) | darn · light | T14 |  |  | 14h<br>18m | farm, gate, config |

## Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **lym peer start, sshd's keys command, root steps run once and the restart after a reboot** | [`peer-start-root-steps`](design-peer-start-root-steps.md)<br>[Sketch](decision-peer-start-root-steps.md) | arras · solid | T15 |  |  | 14h<br>18m | farm, cwd, docs |
| T24 | **lym board triage start and lym board release-offers, with the triage record the dobby concludes from** | [`board-triage-start-verb`](design-board-triage-start-verb.md)<br>[Sketch](decision-board-triage-start-verb.md) | darn · light | T10 |  |  | 2h<br>17m | board, dobby, batten, pattern, docs |
| T31 | **Resume a StopFailure usage-limit stall at the limit's reset** | [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md) | darn · solid | T3<br>T4<br>T8 |  |  | 1h<br>17m | shuttle, claude |

## Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **The peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join** | [`peer-service-pairing`](design-peer-service-pairing.md)<br>[Sketch](decision-peer-service-pairing.md) | arras · solid | T16 |  |  | 14h<br>18m | farm, docs, heddle, pattern |
| T25 | **The run relay as its own core package, with the user note for an operator-only step** | [`run-relay-split`](design-run-relay-split.md)<br>[Sketch](decision-run-relay-split.md) | darn · light | T4<br>T10<br>T24 |  |  | 2h<br>17m | dobby, orch, creel, board, stencil, heddle, cwd, pattern, docs |

## Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | darn · solid | T17 |  |  | 15h<br>18m | farm, deploy |
| T26 | **The autonomy module carries triage, intake and tidy removals through lym verbs** | [`autonomy-board-module`](design-autonomy-board-module.md)<br>[Sketch](decision-autonomy-board-module.md) | darn · light | T25 |  |  | 2h<br>17m | dobby, board, orch, stencil, heddle, pattern, docs |

## Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Check the open concerns the stall watch landing left** | [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md) | darn · light | T26 |  |  | 2h<br>17m | dobby, orch, tender, hibernate |
| T34 | **A farm swaps back to its previous release when a new one breaks it**<br>• After a swap the farm checks its server serves again, and returns to the kept release when it does not | [`farm-release-swap-back`](design-farm-release-swap-back.md) | darn · solid | T17<br>T7 |  |  | 1h<br>18m | farm |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Account cap on sessions holds every run right after a quota reset** | [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md) | darn · solid | T13<br>T4<br>T10<br>T24<br>T25<br>T26<br>T27 |  |  | 2h<br>17m | dobby, claude |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **A Windows farm comes back after a reboot with no window open**<br>• The farm setup script registers a startup task that keeps WSL up and re-points the port proxy, in place of the keeper window | [`farm-boot-restart`](design-farm-boot-restart.md) | darn · solid |  |  |  | 0m<br>0m | farm, deploy, docs |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: keep the farm up overnight with no one watching**<br>• On Septim: pause Windows updates, start WSL at boot, give WSL 48 GB | [`septim-unattended-setup`](design-septim-unattended-setup.md) |  | 58m<br>18m | farm |
