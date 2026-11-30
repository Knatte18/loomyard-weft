# Board

Rendered 2026-11-30 07:05 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs |
| --- | --- | --- | --- | --- |
| P0 | _on_ (hub-wide) | _off_ (hub-wide) | **next** | **8** |

Gate slots `3` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, pawl `light`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 A recorded LLM-session stand-in, llmrec, and the landing queue's session rows on it](project-llm-session-standin.md) (4)

[`llm-session-standin`](design-llm-session-standin.md) · Age 16h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve** | [`llmrec-kit-seams`](design-llmrec-kit-seams.md)<br>[Sketch](decision-llmrec-kit-seams.md) | jacquard · solid | Plan-Burler-Review | neve | 16h<br>16h | testkit, claude, shuttle, landing |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed** | [`llmrec-landing-scenarios`](design-llmrec-landing-scenarios.md)<br>[Sketch](decision-llmrec-landing-scenarios.md) | darn · light | T2 | after T2 | 16h<br>16h | testkit, landing |
| T10 | **The inventory docs and three PATTERN backgrounds name llmrec; a board note lists the session fakes left** | [`llmrec-docs-patterns`](design-llmrec-docs-patterns.md)<br>[Sketch](decision-llmrec-docs-patterns.md) | darn · docs | T2 | after T2 | 16h<br>16h | docs, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds** | [`queue-rows-on-llmrec`](design-queue-rows-on-llmrec.md)<br>[Sketch](decision-queue-rows-on-llmrec.md) | darn · light | T3 | after T3 | 16h<br>16h | loom |

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 12d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>2d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 1d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F2 |  | **Lym posts settle-operator halts to Slack and chases stalled runs** | [`severe-halt-post-stall-chase`](design-severe-halt-post-stall-chase.md) | 18h<br>18h | dobby, slack, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (3)

[`fabric-core`](design-fabric-core.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | Plan-Write | neve | 3d<br>18h | fabric, testkit, shed, stencil, board, heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 | after T26 | 3d<br>20h | fabric, testkit, ide, batten, heddle, reconcile, shed |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 | after T27 | 3d<br>20h | fabric, testkit, pattern, docs |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (7)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of** | [`plan-ahead-check`](design-plan-ahead-check.md)<br>[Sketch](decision-plan-ahead-check.md) | darn · solid | starting · Worktree-Create | neve | 17h<br>17h | loom, shed, stencil, fabric, board, report |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip** | [`ahead-await-merge`](design-ahead-await-merge.md)<br>[Sketch](decision-ahead-await-merge.md) | darn · solid | T12 | after T12 | 17h<br>17h | loom, shed, landing, drift, batten, report |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates** | [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)<br>[Sketch](decision-plan-ahead-plan-inputs.md) | darn · light | T13 | after T13 | 17h<br>17h | loom, parsers, quarry, stencil |
| T22 | **A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass** | [`parked-run-state`](design-parked-run-state.md)<br>[Sketch](decision-parked-run-state.md) | darn · solid | T13 | after T13 | 17h<br>17h | shed, landing, fabric, loom, batten |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review** | [`dependency-await-realign`](design-dependency-await-realign.md)<br>[Sketch](decision-dependency-await-realign.md) | darn · solid | T18<br>T22 | after T18, T22 | 17h<br>17h | loom, landing, drift, stencil |
| T24 | **The dobby frees a parked run's slot, session and window, and resumes it before new starts** | [`dobby-parked-runs`](design-dobby-parked-runs.md)<br>[Sketch](decision-dobby-parked-runs.md) | darn · solid | T22<br>T21 | after T22, T21 | 17h<br>17h | dobby, batten, hibernate, heddle |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain** | [`plan-ahead-start`](design-plan-ahead-start.md)<br>[Sketch](decision-plan-ahead-start.md) | darn · light | T23<br>T24 | after T23, T24 | 17h<br>17h | dobby, shed, batten |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 3d · Owner `neve`

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 | after T28 | 3d<br>20h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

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

[`gate-farm`](design-gate-farm.md) · Age 16h · Owner `neve`

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Farm core: lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move**<br>• `beam: land_notice on` | [`farm-core-connect`](design-farm-core-connect.md)<br>[Sketch](decision-farm-core-connect.md) | jacquard · solid | T30 | after T30 | 16h<br>16h | gate, process, cwd, deploy, pattern |
| T19 | **The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop** | [`farm-runner-namespaces`](design-farm-runner-namespaces.md)<br>[Sketch](decision-farm-runner-namespaces.md) | darn · solid | T9 | after T9 | 16h<br>16h | gate |
| T35 | **The expected-finish chooser between the caller's slots and the farm's** | [`farm-chooser`](design-farm-chooser.md)<br>[Sketch](decision-farm-chooser.md) | darn · light | T9 | after T9 | 16h<br>16h | gate |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **The farm runner's seccomp filter, core-dump limit and redirected environment** | [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)<br>[Sketch](decision-farm-runner-seccomp-env.md) | darn · solid | T19 | after T19 | 16h<br>16h | gate, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **The farm server's start probes and lymfarm --probe** | [`farm-start-probes`](design-farm-start-probes.md)<br>[Sketch](decision-farm-start-probes.md) | darn · light | T20 | after T20 | 16h<br>16h | gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | T34<br>T35 | after T34, T35 | 16h<br>16h | gate |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 | after T36 | 16h<br>16h | gate |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 | after T37 | 16h<br>16h | gate |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 | after T38 | 16h<br>16h | gate |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39<br>T35<br>T21 | after T39, T35, T21 | 16h<br>16h | docs, heddle, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records** | [`farm-tier-run`](design-farm-tier-run.md)<br>[Sketch](decision-farm-tier-run.md) | jacquard · solid | T6 |  | 16h<br>16h | gate, git, reconcile |

## [P0 Root: entries under no project](project-root.md) (17)

Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **README Queue cell holds only a start number; waiting and adopt-held tasks get none** | [`readme-queue-number-only`](design-readme-queue-number-only.md) | darn · light | Darn-Write | neve | 16h<br> | board |
| T4 | **Run checklist says waiting on nothing while the run waits on a gate or an agent** | [`checklist-waiting-on-nothing`](design-checklist-waiting-on-nothing.md) | darn · light | Darn-Write | neve | 17m<br>16m | loom |
| T8 | **Bench the Weaver tuning: start context, re-read tokens and test time per batch** | [`weaver-tuning-bench`](design-weaver-tuning-bench.md) | darn · docs | Darn-Write | neve | 18h<br>16h | weaver |
| T30 | **Gate tier runs get a low CPUWeight so the desktop wins the CPU across cgroups** | [`gate-runs-low-cpuweight-scope`](design-gate-runs-low-cpuweight-scope.md) | darn · solid | Code-Burler-Fix | neve | 17h<br>16h | gate, process, reed |
| T32 | **lym config beam refuses autonomy=unattended: a loader decodes it as bool** | [`config-beam-refuses-unattended`](design-config-beam-refuses-unattended.md) | darn · light | landing · Finalize | neve | 17h<br>16h | config, dobby |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **KDE desktops: beams keep their desktop across restarts, runs land on the run desktop, and it retiles itself** | [`kde-desktop-placement`](design-kde-desktop-placement.md) | darn · solid |  | 1 | 3m<br>2m | desktop, termwindow |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | T32 | after T32 | 1d<br>16h | dobby, config, orch, heddle |

### Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

### Bugs (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Profiles carry review bounds for pawl, which has no review round** | [`pawl-profiles-inert`](design-pawl-profiles-inert.md) | 1m<br>1m | profiles, pawl, board |
| B2 |  | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | 18m<br>18m |  |

### Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) |  | 16h<br>16h | docs |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>16h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E6 |  | **A hub-wide cap on runs in flight across the prime and every beam** | [`hub-wide-max-runs`](design-hub-wide-max-runs.md) |  | 2m<br>2m | dobby, config |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 18h<br>17h | gate, fabric, loom |

### Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 2d<br>18h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>17h | shed, weaver |

### Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T31 | **darn writer asks its parent to run a reported failure test, which the orch never does** | [`darn-asks-parent-for-test-run`](design-darn-asks-parent-for-test-run.md) | 17h<br>16h | darn, stencil |
