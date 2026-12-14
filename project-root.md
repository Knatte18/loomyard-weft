# P0 Root: entries under no project

Rendered 2026-12-14 16:24 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Scope Rust gate runs by plan glyphs** | [`rust-gate-plan-glyphs`](design-rust-gate-plan-glyphs.md) | darn | Darn-Write | neve | `A [1]` | 4h<br>2h | gate, quarry |
| T2 | **Serve the gate farm from lym itself and retire lymfarm** | [`lym-farm-serve`](design-lym-farm-serve.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 50m<br>50m | farm, gate, docs |
| T3 | **Hub view Now panels: hub run counts, gate runs and the inbox read** | [`hub-view-now`](design-hub-view-now.md)<br>[Sketch](decision-hub-view-now.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 2h<br>2h | gate, landing, config, docs |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode** | [`hub-view-actions`](design-hub-view-actions.md)<br>[Sketch](decision-hub-view-actions.md) | arras · solid | T3 |  |  | 2h<br>2h | process, fabric, cwd, dobby, gate, farm, docs |
| T10 | `parked` **Let the farm pin a release key and swap its server only to a verified, newer release**<br>• **Parked**: waits on the operator's release trust hand steps, filed as a user note once release-sign-install lands (operator, 2026-12-14) | [`farm-release-swap`](design-farm-release-swap.md)<br>[Sketch](decision-farm-release-swap.md) | arras · solid | T2 |  |  | 3h<br>50m | farm, gate, docs, heddle, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Hub view Runs layout with the markdown renderer** | [`hub-view-runs`](design-hub-view-runs.md)<br>[Sketch](decision-hub-view-runs.md) | darn · light | T7 |  |  | 2h<br>2h | config, docs |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · solid | T11 |  |  | 2h<br>2h | board, report, process, config, docs, pattern |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Test viewcli's A5 pull-request read end to end** | [`hub-view-now-followup-802cd0`](design-hub-view-now-followup-802cd0.md) | motif · light |  |  |  | 1m<br>1m | landing |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Pin Neve's release key on each receiving machine**<br>• Create Neve's release key, hand-deploy receivers and farm-paired machines, and trust the key on each | [`release-trust-hand-steps`](design-release-trust-hand-steps.md) |  | 0m<br>0m | deploy, farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>7d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 1d<br>1d | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 6h<br>50m | farm, creel |
