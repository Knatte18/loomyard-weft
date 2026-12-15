# Board

Rendered 2026-12-15 08:59 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 15d 10h left, until Dec 30 19:48 UTC; `B [2]` 13d left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Tent: a Claude token refresh outside the tent ends every tented agent on that account** | [`tent-login-refresh-kills-start`](design-tent-login-refresh-kills-start.md) | darn · light | T9 |  |  | 50m<br>36m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 8d<br>18h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · light | Code-Burler-Review | neve | `B [2]` | 19h<br>19h | board, report, process, config, docs, pattern |

### Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Recipe ladder: motif for new building, arras only after motif and past four darns, every Sketch part light**<br>• Arras with solid costs $53 a run against $7 for darn with light; raddle picks arras too readily and gives it solid by default | [`raddle-arras-only-when-needed`](design-raddle-arras-only-when-needed.md) | darn · light | T18 |  |  | 13h<br>13m | stencil, loom, board, profiles |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T18 |  |  | 16h<br>16h | config |
| T7 | **Board writes leave renders uncommitted in Bolt until the pusher runs, and a landing then refuses** | [`board-render-commits-at-write`](design-board-render-commits-at-write.md) | darn · light | T18 |  |  | 1h<br>1h | board, fabric |
| T9 | **Hub view: gate list, farm pairing and state, and idle-orch inbox fixes** | [`hub-view-panel-fixes`](design-hub-view-panel-fixes.md) | darn · light | T18 |  |  | 1h<br>1h | farm, gate, shuttle |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Tent: Bolt board commits and records pulls through the broker** | [`tent-bolt-git-via-broker`](design-tent-bolt-git-via-broker.md) | darn · light | T7 |  |  | 1h<br>1h | fabric, board |
| T12 | **Farm pairing per machine, not per hub** | [`farm-pair-per-machine`](design-farm-pair-per-machine.md) | darn · light | T9 |  |  | 1h<br>1h | farm |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | darn · light | T10 |  |  | 1h<br>1h | fabric |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  |  | 8d<br>19m | codex, shuttle |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 1d<br>1d | shuttle |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the arras plan perch after the second-round study**<br>• second Plan-Review round on solid arras found 14 uncaught defects in 10 runs at $5.27 a run | [`arras-second-pl-cae873-decisions`](design-arras-second-pl-cae873-decisions.md) |  | 1m<br>1m |  |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 23h<br>1h | farm, creel |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Measure what a second Plan-Review round on arras catches and costs**<br>• from landed run records: second plan round findings sorted against Code-Review and gates, and its price | [`arras-second-plan-review-worth`](design-arras-second-plan-review-worth.md) |  | 9m<br>9m | loom, report |
