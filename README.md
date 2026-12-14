# Board

Rendered 2026-12-14 07:15 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | _batch_ (default) | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 16d 12h left, until Dec 30 19:48 UTC; `B [2]` 14d 2h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (7)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Run tented merge steps and Master's reset on the host on the own branch** | [`tent-git-host-runs`](design-tent-git-host-runs.md)<br>[Sketch](decision-tent-git-host-runs.md) | arras · solid | Parent-Align | neve | `A [1]` | 14h<br>14h | fabric, git, creel, loom, webster, shuttle, cwd, pattern, stencil |
| T6 | **Send a tented session's git writes through a git shim and a typed broker request** | [`tent-git-shim-broker`](design-tent-git-shim-broker.md)<br>[Sketch](decision-tent-git-shim-broker.md) | arras · solid | Dependency-Await · parked ahead of tent-git-host-runs | neve | `A [1]` | 14h<br>14h | shuttle, claude, creel, git, fabric, cwd, cli, pattern |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Let a tented session read the whole hub directory** | [`tent-prime-claude-settings-read`](design-tent-prime-claude-settings-read.md) | darn · light | T6 |  |  | 11h<br>19m | shuttle, claude |
| T7 | **Drop the tent's code-store write grants and refuse a tent that can still write it** | [`tent-git-grants-drop`](design-tent-git-grants-drop.md)<br>[Sketch](decision-tent-git-grants-drop.md) | darn · light | T4<br>T6 |  |  | 14h<br>11h | shuttle, pattern |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 7d<br>12h | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 2d<br>2d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed** | [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md) | T7 |  | 11h<br>11h | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Throttle a farm machine for a while with one verb and a reed status-bar toggle** | [`farm-throttle-switch`](design-farm-throttle-switch.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 11h<br>11h | gate, farm, reed |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Sketch the hub view as static SVGs with the operator** | [`gui-sketches`](design-gui-sketches.md) | sampler |  |  |  | 16h<br>11h | board, docs |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Run lym reed retile on osl46 and check the panes tile**<br>• Trial 2 of the kwinplace session-bus proof, left out of its run. | [`kwinplace-retile-trial`](design-kwinplace-retile-trial.md) |  | 14h<br>14h | reed |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>6d | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Show the farm state and its throttle toggle in the hub view** | [`hub-view-farm-state`](design-hub-view-farm-state.md) | T3<br>T5 |  | 11h<br>11h | board, farm |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 16h<br>14h | shuttle |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Pick which harness gaps and which language the survey ranks to act on**<br>• Operator picks from the harness gap survey ranked gaps and language choice | [`harness-gap-survey-decisions`](design-harness-gap-survey-decisions.md) |  | 11h<br>11h |  |
| F3 |  | **Decide whether the farm tier2 after figure needs more runs**<br>• Farm tier2 after the throttle: one run, 87 s, back at the -p=16 median | [`farm-tier2-throttle-decisions`](design-farm-tier2-throttle-decisions.md) |  | 1m<br>1m |  |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Bench a whole-tree tier2 call on the farm after the throttle came off** | [`farm-tier2-after-throttle`](design-farm-tier2-after-throttle.md) |  | 11h<br>11h | gate, farm |
