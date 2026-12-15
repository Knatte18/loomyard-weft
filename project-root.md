# P0 Root: entries under no project

Rendered 2026-12-15 06:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Compare a darn light run with one plain Claude session on the same two tasks**<br>• Cost and caught findings per arm, two landed darn light tasks re-done by one unreviewed session | [`harness-cost-bench`](design-harness-cost-bench.md) | darn · research | landing · Finalize | neve | `A [1]` | 10h<br>10h | loom, report |
| T10 | **Let the farm pin a release key and swap its server only to a verified, newer release** | [`farm-release-swap`](design-farm-release-swap.md)<br>[Sketch](decision-farm-release-swap.md) | arras · solid | Code-Burler-Fix | neve | `B [2]` | 18h<br>13h | farm, gate, docs, heddle, pattern |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · light |  | 1 |  | 17h<br>17h | board, report, process, config, docs, pattern |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Raddle chooses arras only when darn cannot build the part, and an arras task with a Sketch runs light**<br>• Arras with solid costs $53 a run against $7 for darn with light; raddle picks arras too readily and gives it solid by default | [`raddle-arras-only-when-needed`](design-raddle-arras-only-when-needed.md) | darn · light | T18 |  |  | 10h<br>10h | stencil, loom, board, profiles |
| T5 | **Build the dev lym statically outside macOS**<br>• A dev hub sends its dynamically linked dev lym to the farm, which may lack its C library | [`dev-lym-static-farm`](design-dev-lym-static-farm.md) | darn · light | T10 |  |  | 14h<br>14h | deploy, farm |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T18 |  |  | 14h<br>14h | config |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Keep the farm server's git off tenter's freeze verb**<br>• Since lym serves the farm, its git runs through lym tenter freeze when a tenter start is registered, and the stray-file check skips silently | [`farm-git-off-tenter-freeze`](design-farm-git-off-tenter-freeze.md) | darn · light | T10<br>T5 |  |  | 11h<br>11h | farm, gate, git |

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
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 21h<br>13h | farm, creel |

## Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T11 | **Hub view Runs layout with the markdown renderer** | [`hub-view-runs`](design-hub-view-runs.md)<br>[Sketch](decision-hub-view-runs.md) |  | 17h<br>17h | config, docs |
| U1 | **Pin Neve's release key on each receiving machine**<br>• Create Neve's release key, hand-deploy each receiving machine, and trust the key on each | [`release-trust-hand-steps`](design-release-trust-hand-steps.md) |  | 14h<br>13h | deploy, farm |
