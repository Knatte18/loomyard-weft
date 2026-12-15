# P0 Root: entries under no project

Rendered 2026-12-15 08:59 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · light | Code-Burler-Review | neve | `B [2]` | 19h<br>19h | board, report, process, config, docs, pattern |

## Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Recipe ladder: motif for new building, arras only after motif and past four darns, every Sketch part light**<br>• Arras with solid costs $53 a run against $7 for darn with light; raddle picks arras too readily and gives it solid by default | [`raddle-arras-only-when-needed`](design-raddle-arras-only-when-needed.md) | darn · light | T18 |  |  | 13h<br>13m | stencil, loom, board, profiles |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T18 |  |  | 16h<br>16h | config |
| T7 | **Board writes leave renders uncommitted in Bolt until the pusher runs, and a landing then refuses** | [`board-render-commits-at-write`](design-board-render-commits-at-write.md) | darn · light | T18 |  |  | 1h<br>1h | board, fabric |
| T9 | **Hub view: gate list, farm pairing and state, and idle-orch inbox fixes** | [`hub-view-panel-fixes`](design-hub-view-panel-fixes.md) | darn · light | T18 |  |  | 1h<br>1h | farm, gate, shuttle |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Tent: Bolt board commits and records pulls through the broker** | [`tent-bolt-git-via-broker`](design-tent-bolt-git-via-broker.md) | darn · light | T7 |  |  | 1h<br>1h | fabric, board |
| T12 | **Farm pairing per machine, not per hub** | [`farm-pair-per-machine`](design-farm-pair-per-machine.md) | darn · light | T9 |  |  | 1h<br>1h | farm |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | darn · light | T10 |  |  | 1h<br>1h | fabric |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 8d<br>19m | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 1d<br>1d | shuttle |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the arras plan perch after the second-round study**<br>• second Plan-Review round on solid arras found 14 uncaught defects in 10 runs at $5.27 a run | [`arras-second-pl-cae873-decisions`](design-arras-second-pl-cae873-decisions.md) |  | 1m<br>1m |  |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 23h<br>1h | farm, creel |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Measure what a second Plan-Review round on arras catches and costs**<br>• from landed run records: second plan round findings sorted against Code-Review and gates, and its price | [`arras-second-plan-review-worth`](design-arras-second-plan-review-worth.md) |  | 9m<br>9m | loom, report |
