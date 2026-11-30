# Board

Rendered 2026-11-30 08:30 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs |
| --- | --- | --- | --- | --- |
| P0 | **unattended** | _off_ (hub-wide) | **next** | **8** |

Gate slots `3` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 12d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>3d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 1d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Lym posts settle-operator halts to Slack and chases stalled runs** | [`severe-halt-post-stall-chase`](design-severe-halt-post-stall-chase.md) | darn · solid | T21 |  | 20h<br>1h | dobby, slack, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (3)

[`fabric-core`](design-fabric-core.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | Webster | neve | 3d<br>19h | fabric, testkit, shed, stencil, board, heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 |  | 3d<br>22h | fabric, testkit, ide, batten, heddle, reconcile, shed |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 |  | 3d<br>22h | fabric, testkit, pattern, docs |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (7)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of** | [`plan-ahead-check`](design-plan-ahead-check.md)<br>[Sketch](decision-plan-ahead-check.md) | darn · solid | Code-Burler-Fix | neve | 19h<br>19h | loom, shed, stencil, fabric, board, report |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip** | [`ahead-await-merge`](design-ahead-await-merge.md)<br>[Sketch](decision-ahead-await-merge.md) | darn · solid | T12 |  | 19h<br>19h | loom, shed, landing, drift, batten, report |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates** | [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)<br>[Sketch](decision-plan-ahead-plan-inputs.md) | darn · light | T13 |  | 19h<br>19h | loom, parsers, quarry, stencil |
| T22 | **A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass** | [`parked-run-state`](design-parked-run-state.md)<br>[Sketch](decision-parked-run-state.md) | darn · solid | T13 |  | 19h<br>19h | shed, landing, fabric, loom, batten |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review** | [`dependency-await-realign`](design-dependency-await-realign.md)<br>[Sketch](decision-dependency-await-realign.md) | darn · solid | T18<br>T22 |  | 19h<br>19h | loom, landing, drift, stencil |
| T24 | **The dobby frees a parked run's slot, session and window, and resumes it before new starts** | [`dobby-parked-runs`](design-dobby-parked-runs.md)<br>[Sketch](decision-dobby-parked-runs.md) | darn · solid | T22<br>T21<br>T5 |  | 19h<br>1h | dobby, batten, hibernate, heddle |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain** | [`plan-ahead-start`](design-plan-ahead-start.md)<br>[Sketch](decision-plan-ahead-start.md) | darn · light | T23<br>T24 |  | 19h<br>19h | dobby, shed, batten |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 4d · Owner `neve`

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 |  | 3d<br>22h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: Landlock and a seccomp connect supervisor](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 3d · Owner `neve`

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: kernel-attached sender identity, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 3d<br>3d | creel, cwd |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ruleset, connect filter, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 3d<br>3d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern |
| T15 | `draft` **The closed area's AppArmor fallback barrier, built only when the OSL-1046 probe fails** | [`area-apparmor-barrier`](design-area-apparmor-barrier.md)<br>[Sketch](decision-area-apparmor-barrier.md) | darn · solid | T14 |  | 3d<br>3d | process |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T15 |  | 3d<br>1d | termwindow, hibernate, batten, ide, deploy, reed |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (11)

[`gate-farm`](design-gate-farm.md) · Age 17h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Farm core: lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move**<br>• `beam: land_notice on` | [`farm-core-connect`](design-farm-core-connect.md)<br>[Sketch](decision-farm-core-connect.md) | jacquard · solid | Plan-Burler-Review | neve | 17h<br>17h | gate, process, cwd, deploy, pattern |

### Draft (10)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records** | [`farm-tier-run`](design-farm-tier-run.md)<br>[Sketch](decision-farm-tier-run.md) | jacquard · solid | T6 |  | 17h<br>17h | gate, git, reconcile |
| T19 | `draft` **The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop** | [`farm-runner-namespaces`](design-farm-runner-namespaces.md)<br>[Sketch](decision-farm-runner-namespaces.md) | darn · solid | T9 |  | 17h<br>17h | gate |
| T20 | `draft` **The farm runner's seccomp filter, core-dump limit and redirected environment** | [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)<br>[Sketch](decision-farm-runner-seccomp-env.md) | darn · solid | T19 |  | 17h<br>17h | gate, pattern |
| T34 | `draft` **The farm server's start probes and lymfarm --probe** | [`farm-start-probes`](design-farm-start-probes.md)<br>[Sketch](decision-farm-start-probes.md) | darn · light | T20 |  | 17h<br>17h | gate |
| T35 | `draft` **The expected-finish chooser between the caller's slots and the farm's** | [`farm-chooser`](design-farm-chooser.md)<br>[Sketch](decision-farm-chooser.md) | darn · light | T9 |  | 17h<br>17h | gate |
| T36 | `draft` **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | T34<br>T35 |  | 17h<br>17h | gate |
| T37 | `draft` **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 |  | 17h<br>17h | gate |
| T38 | `draft` **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 17h<br>17h | gate |
| T39 | `draft` **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 17h<br>17h | gate |
| T40 | `draft` **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39<br>T35<br>T21 |  | 17h<br>17h | docs, heddle, gate |

## [P0 Root: entries under no project](project-root.md) (21)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Finalize waits briefly to gather a landing batch** | [`landing-batch-gather-window`](design-landing-batch-gather-window.md) | darn · solid | Darn-Write | neve | 51m<br>47m | landing, gate |
| T3 | **A hub-wide cap on runs in flight across the prime and every beam** | [`hub-wide-max-runs`](design-hub-wide-max-runs.md) | darn · light | Code-Burler-Fix | neve | 1h<br>1h | dobby, config |
| T11 | **KDE desktops: beams keep their desktop across restarts, runs land on the run desktop, and it retiles itself** | [`kde-desktop-placement`](design-kde-desktop-placement.md) | darn · solid | Code-Burler-Fix | neve | 1h<br>1h | desktop, termwindow |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | Code-Burler-Fix | neve | 1d<br>18h | dobby, config, orch, heddle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) | darn · light |  | 1 | 18h<br>0m | docs |

### Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

### Bugs (8)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Trace why a running run shows waiting on nothing while nothing happens** | [`waiting-on-nothing-cause`](design-waiting-on-nothing-cause.md) |  | 15m<br>15m | loom, cli |
| B2 |  | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) |  | 1h<br>1h |  |
| B3 |  | **Weaver batches peak above the context budget their estimates stay under** | [`weaver-batch-budget-overrun`](design-weaver-batch-budget-overrun.md) |  | 15m<br>15m | weaver, webster |
| B4 |  | **A githubclient test failed once in a plan verify and passed on rerun** | [`githubclient-flaky-test`](design-githubclient-flaky-test.md) |  | 15m<br>15m | testkit |
| B5 |  | **Window placement keeps other hubs lym windows tiled on a shared desktop** | [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md) | T11 | 3m<br>3m | desktop |
| B6 |  | **Burler reviewer's fix key can require a parent message the fixer is forbidden to send** | [`burler-fix-key-parent-message`](design-burler-fix-key-parent-message.md) |  | 0m<br>0m | burler, stencil |
| B7 |  | **Batch gate fails in testkit/tmuxrec on leftover processes named after reedcli tests** | [`tmuxrec-leftover-reedcli-procs`](design-tmuxrec-leftover-reedcli-procs.md) |  | 0m<br>0m | testkit, reed |
| B8 |  | **batten run reports origin unreachable when the task branch tip is a corrupt git object** | [`batten-corrupt-object-error`](design-batten-corrupt-object-error.md) |  | 0m<br>0m | batten, git |

### Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Batch recorded done leaves no record of a batch gate that exited 1 on an unrelated failure** | [`batch-report-unrelated-gate-fail`](design-batch-report-unrelated-gate-fail.md) |  | 0m<br>0m | webster, report |
| E2 |  | **burler fixer is not told to check a changed test still fails with the defect in place** | [`fixer-test-fails-on-defect`](design-fixer-test-fails-on-defect.md) |  | 0m<br>0m | burler, stencil |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>17h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 20h<br>18h | gate, fabric, loom |

### Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 2d<br>19h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>18h | shed, weaver |
