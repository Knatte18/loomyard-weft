# Board

Rendered 2026-12-15 07:13 UTC; every age below is as of then.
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
| Re-login | `A [1]` 15d 12h left, until Dec 30 19:48 UTC; `B [2]` 13d 2h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Route a tented session's records and board git writes through the broker**<br>• Close Bolt's common dir objects, refs and logs grants, the gap the code store's read-only grants leave | [`tent-records-git-via-broker`](design-tent-records-git-via-broker.md) | darn · light | Darn-Write | neve | `B [2]` | 19h<br>12h |  |
| T8 | **Require tenter's harden-confinement release and keep the agent policy in parity**<br>• lym requires tenter v0.6.0; harden-confinement refuses home reads, links under write grants and moves the store lock | [`tenter-harden-bump`](design-tenter-harden-bump.md) | darn · light | starting · Seed-Child | neve |  | 11h<br>11h | shuttle |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 8d<br>16h | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 3d<br>3d | codex, shuttle |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed** | [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md) |  | 1d<br>13h | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (15)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Build the dev lym statically outside macOS**<br>• A dev hub sends its dynamically linked dev lym to the farm, which may lack its C library | [`dev-lym-static-farm`](design-dev-lym-static-farm.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 14h<br>14h | deploy, farm |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · light | Plan-Burler-Review | neve | `B [2]` | 17h<br>17h | board, report, process, config, docs, pattern |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Keep the farm server's git off tenter's freeze verb**<br>• Since lym serves the farm, its git runs through lym tenter freeze when a tenter start is registered, and the stray-file check skips silently | [`farm-git-off-tenter-freeze`](design-farm-git-off-tenter-freeze.md) | darn · light | T5 |  |  | 11h<br>11h | farm, gate, git |
| T4 | **Raddle chooses arras only when darn cannot build the part, and an arras task with a Sketch runs light**<br>• Arras with solid costs $53 a run against $7 for darn with light; raddle picks arras too readily and gives it solid by default | [`raddle-arras-only-when-needed`](design-raddle-arras-only-when-needed.md) | darn · light | T18 |  |  | 11h<br>11h | stencil, loom, board, profiles |
| T6 | **Seed the halted run's autonomy through configengine in viewcli's test**<br>• seedHaltedRun writes beam config by hand, which PATTERN-test-stand-ins forbids | [`viewcli-halt-seed-config-set`](design-viewcli-halt-seed-config-set.md) | darn · light | T18 |  |  | 14h<br>14h | config |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Board writes leave renders uncommitted in Bolt until the pusher runs, and a landing then refuses** | [`board-render-commits-at-write`](design-board-render-commits-at-write.md) | darn · light | T18<br>T2 |  |  | 1m<br>0m | board, fabric |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>7d | codex, claude |

### Bugs (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Hub view: gate panel lists every gate run of every hub for 24 hours** | [`hub-view-gate-list-too-long`](design-hub-view-gate-list-too-long.md) | T18 |  | 3m<br>3m | gate |
| B2 |  | **Hub view: farm panel says unpaired for a hub whose machine is paired with another hub** | [`hub-view-farm-unpaired-per-hub`](design-hub-view-farm-unpaired-per-hub.md) | T18 |  | 3m<br>3m | farm |
| B3 |  | **Hub view: an idle prime session counts as an ask in the inbox** | [`hub-view-idle-orch-as-ask`](design-hub-view-idle-orch-as-ask.md) | T18 |  | 3m<br>3m | shuttle |
| B4 |  | **Hub view: says farm down when only the hub's listener is not running** | [`hub-view-farm-down-listener-idle`](design-hub-view-farm-down-listener-idle.md) | T18 |  | 3m<br>3m | farm |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Tent: Bolt board commits and records pulls through the broker** | [`tent-bolt-git-via-broker`](design-tent-bolt-git-via-broker.md) | T2 |  | 1m<br>1m | fabric, board |
| E3 |  | **Tent: drop the Bolt git write grants once every records write goes through the broker** | [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md) | E2 |  | 1m<br>1m | fabric |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 1d<br>1d | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 21h<br>6m | farm, creel |
