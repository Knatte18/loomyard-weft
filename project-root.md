# P0 Root: entries under no project

Rendered 2026-12-15 08:12 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · light | Weave · Weaver | neve | `B [2]` | 18h<br>18h | board, report, process, config, docs, pattern |

## Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Raddle chooses arras only when darn cannot build the part, and an arras task with a Sketch runs light**<br>• Arras with solid costs $53 a run against $7 for darn with light; raddle picks arras too readily and gives it solid by default | [`raddle-arras-only-when-needed`](design-raddle-arras-only-when-needed.md) | darn · light | T18 |  |  | 12h<br>12h | stencil, loom, board, profiles |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T18 |  |  | 15h<br>15h | config |
| T7 | **Board writes leave renders uncommitted in Bolt until the pusher runs, and a landing then refuses** | [`board-render-commits-at-write`](design-board-render-commits-at-write.md) | darn · light | T18 |  |  | 1h<br>59m | board, fabric |
| T9 | **Hub view: gate list, farm pairing and state, and idle-orch inbox fixes** | [`hub-view-panel-fixes`](design-hub-view-panel-fixes.md) | darn · light | T18 |  |  | 1h<br>57m | farm, gate, shuttle |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Tent: Bolt board commits and records pulls through the broker** | [`tent-bolt-git-via-broker`](design-tent-bolt-git-via-broker.md) | darn · light | T7 |  |  | 1h<br>57m | fabric, board |
| T12 | **Farm pairing per machine, not per hub** | [`farm-pair-per-machine`](design-farm-pair-per-machine.md) | darn · light | T9 |  |  | 57m<br>55m | farm |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | darn · light | T10 |  |  | 1h<br>57m | fabric |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **A card gate tests a package the card deletes and fails on directory not found** | [`card-gate-deleted-package`](design-card-gate-deleted-package.md) | darn · light |  |  |  | 0m<br>0m | webster, gate |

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
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 22h<br>1h | farm, creel |
