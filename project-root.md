# P0 Root: entries under no project

Rendered 2026-12-14 16:37 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Scope Rust gate runs by plan glyphs** | [`rust-gate-plan-glyphs`](design-rust-gate-plan-glyphs.md) | darn | Code-Burler-Fix | neve | `A [1]` | 4h<br>2h | gate, quarry |
| T3 | **Hub view Now panels: hub run counts, gate runs and the inbox read** | [`hub-view-now`](design-hub-view-now.md)<br>[Sketch](decision-hub-view-now.md) | darn · light | landing · Finalize | neve | `A [1]` | 3h<br>3h | gate, landing, config, docs |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Test viewcli's A5 pull-request read end to end** | [`hub-view-now-followup-802cd0`](design-hub-view-now-followup-802cd0.md) | darn · light | T3 |  |  | 14m<br>13m | landing |
| T7 | **Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode** | [`hub-view-actions`](design-hub-view-actions.md)<br>[Sketch](decision-hub-view-actions.md) | arras · solid | T3 |  |  | 3h<br>3h | process, fabric, cwd, dobby, gate, farm, docs |
| T10 | **Let the farm pin a release key and swap its server only to a verified, newer release** | [`farm-release-swap`](design-farm-release-swap.md)<br>[Sketch](decision-farm-release-swap.md) | arras · solid | U1 |  |  | 4h<br>13m | farm, gate, docs, heddle, pattern |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Build the dev lym statically outside macOS**<br>• A dev hub sends its dynamically linked dev lym to the farm, which may lack its C library | [`dev-lym-static-farm`](design-dev-lym-static-farm.md) | darn · light | T10<br>T7 |  |  | 6m<br>6m | deploy, farm |
| T11 | **Hub view Runs layout with the markdown renderer** | [`hub-view-runs`](design-hub-view-runs.md)<br>[Sketch](decision-hub-view-runs.md) | darn · light | T7 |  |  | 3h<br>3h | config, docs |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · solid | T11 |  |  | 3h<br>3h | board, report, process, config, docs, pattern |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T3<br>T11<br>T18<br>T4 |  |  | 6m<br>5m | config |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Pin Neve's release key on each receiving machine**<br>• Create Neve's release key, hand-deploy receivers and farm-paired machines, and trust the key on each | [`release-trust-hand-steps`](design-release-trust-hand-steps.md) |  | 13m<br>13m | deploy, farm |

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
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 7h<br>1h | farm, creel |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Serve the gate farm from lym itself and retire lymfarm** | [`lym-farm-serve`](design-lym-farm-serve.md) |  | 1h<br>1h | farm, gate, docs |
