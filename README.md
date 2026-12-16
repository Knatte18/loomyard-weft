# Board

Rendered 2026-12-16 19:21 UTC; every age below is as of then.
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
| Re-login | `A [1]` 14d left, until Dec 30 19:48 UTC; `B [2]` 11d 14h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (4)

[`peer-machines`](design-peer-machines.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Give the farm its own module, and join a peer by starting it**<br>• Pull the farm and peer code into its own Go module with a light test suite, then make joining a peer one start and one approval | [`farm-own-boundary`](design-farm-own-boundary.md) | motif | Discussion-Burler-Review | neve | `B [2]` | 2h<br>1h | farm |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm-user server follows the operator's verified release** | [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md) | motif · light | T1 |  |  | 50m<br>49m | farm, deploy |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• **Parked**: runs only when the operator is home with Neve and Septim and says go (operator, 2026-12-16)<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) |  | 11h<br>52m | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Move creel machine mail from the Slack relay onto peer links** | [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md) | T1 |  | 3m<br>3m | creel, farm |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Third tenter trial on the sandbox hubs lyt, cs and sbone**<br>• Recheck daily use and cost on lyt, and run steps 1 to 5 on cs and sbone, before loomyard turns tenting on | [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md) | darn · driver | Darn-Write | neve | `B [2]` | 1h<br>1h | shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Let a tented agent drive its sandbox hubs through lym verbs**<br>• A tented agent runs lym verbs on the hubs its creel.sandbox_hubs lists through the broker, with no file grant there | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md)<br>[Sketch](decision-loomyard-tenter-grants-lyt.md) | raddle |  | 1 |  | 3d<br>0m | shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Make a commit through the git shim fast**<br>• Cut the brokered commit from about 200 ms while keeping it synchronous | [`gitshim-faster-commit`](design-gitshim-faster-commit.md) | darn · solid | T3 |  |  | 1h<br>38m | git |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Run agents on the git shim without the rest of tenting**<br>• A shim state of shuttle.tenting that puts the git shim on PATH with no tenter confinement | [`tenting-shim-only`](design-tenting-shim-only.md) | darn · solid | T3<br>T8 |  |  | 1h<br>48m | shuttle, git |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Triage at full releases its tasks and takes notes that wait**<br>• At beam.autonomy full the triage agent turns waiting notes into tasks with depends_on and releases each task itself, bar feature | [`triage-full-releases`](design-triage-full-releases.md) | darn · solid | landing · Finalize | neve | `B [2]` | 32m<br>32m | dobby, orch |
| T10 | **Find the stalls the dobby stall watch missed**<br>• Read two weeks of run records and hub events for runs that stood stalled with no nudge, chase or piecer, and name each cause | [`stall-watch-holes`](design-stall-watch-holes.md) | darn · research | Darn-Write | neve | `A [1]` | 12m<br>12m | dobby |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Tenter start check outlasts drift's 30s capture start window on a git store with many loose objects** | [`tenter-check-slow-loose-objects`](design-tenter-check-slow-loose-objects.md) | darn · light | T3 |  |  | 50m<br>49m | drift, shuttle |
| T12 | **Make full autonomy a module that works through lym verbs**<br>• Run machinery becomes core at every level; full becomes one module that does board work through lym verbs and mails the orch | [`autonomy-full-module`](design-autonomy-full-module.md) | motif | T4<br>T10 |  |  | 16m<br>11m | dobby, orch, arbiter, shed |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Step loop keeps reading running over a weaver session idle-stalled on an API error** | [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md) | darn · light | T3<br>T2 |  |  | 50m<br>49m | shuttle, shed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded** | [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md) | darn · light | T5 |  |  | 50m<br>49m | shed |

### Bugs (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **The chase of a halted batten run names no batten verb**<br>• The orch resumed the child, read the chase as settled, and the batten stop stood 808 minutes | [`batten-halt-chase-wrong-verb`](design-batten-halt-chase-wrong-verb.md) | T10 |  | 0m<br>0m | dobby, batten |
| B2 |  | **A pause lym sets itself holds the stall watch off without end**<br>• The push check paused a run, and it stood 66 and 166 minutes with no nudge, chase or notice | [`lym-pause-holds-stall-watch`](design-lym-pause-holds-stall-watch.md) | T10 |  | 0m<br>0m | dobby, tender |
| B3 |  | **A standing stall is told once and then never again**<br>• After one chase and at most one post the dobby is silent however long the run stands | [`stall-told-once-then-silent`](design-stall-told-once-then-silent.md) | T10 |  | 0m<br>0m | dobby |
| B4 |  | **The hold a piecer is given is always refused**<br>• lym tender pause and revive let an agent act only on its own pair, and a piecer has none | [`piecer-hold-always-refused`](design-piecer-hold-always-refused.md) | T10 |  | 0m<br>0m | dobby, tender |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide what follows from the stall watch study**<br>• Four findings of the stall watch report ask for a decision | [`stall-watch-holes-decisions`](design-stall-watch-holes-decisions.md) | T10 |  | 0m<br>0m | dobby |
