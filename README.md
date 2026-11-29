# Board

Rendered 2026-11-29 14:29 UTC; every age below is as of then.
Prime owner: `neve`.

Hub-wide default: autonomy `on` · PR setting `off`.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 A recorded LLM-session stand-in, llmrec, and the landing queue's session rows on it](project-llm-session-standin.md) (4)

[`llm-session-standin`](design-llm-session-standin.md) · Age 23m · Owner `neve`

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve** | [`llmrec-kit-seams`](design-llmrec-kit-seams.md)<br>[Sketch](decision-llmrec-kit-seams.md) | jacquard · solid | T20 |  | 23m<br>23m | testkit, claude, shuttle, landing |
| T3 | `draft` **The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed** | [`llmrec-landing-scenarios`](design-llmrec-landing-scenarios.md)<br>[Sketch](decision-llmrec-landing-scenarios.md) | darn · light | T2 |  | 23m<br>23m | testkit, landing |
| T5 | `draft` **The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds** | [`queue-rows-on-llmrec`](design-queue-rows-on-llmrec.md)<br>[Sketch](decision-queue-rows-on-llmrec.md) | darn · light | T3<br>T19 |  | 23m<br>23m | loom |
| T10 | `draft` **The inventory docs and three PATTERN backgrounds name llmrec; a board note lists the session fakes left** | [`llmrec-docs-patterns`](design-llmrec-docs-patterns.md)<br>[Sketch](decision-llmrec-docs-patterns.md) | darn · docs | T2 |  | 23m<br>23m | docs, pattern |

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
| F2 |  | **Lym posts settle-operator halts to Slack and chases stalled runs** | [`severe-halt-post-stall-chase`](design-severe-halt-post-stall-chase.md) | 2h<br>1h | dobby, slack, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (3)

[`fabric-core`](design-fabric-core.md) · Age 2d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | T11 | 2 | 2d<br>1h | fabric, testkit, shed, stencil, board, heddle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 | 3 | 2d<br>4h | fabric, testkit, ide, batten, heddle, reconcile, shed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 | 4 | 2d<br>4h | fabric, testkit, pattern, docs |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (7)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 1d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Ahead-Check snapshots a dependency's record and plan and takes the plan-ahead verdict; the board marks ahead_of** | [`plan-ahead-check`](design-plan-ahead-check.md)<br>[Sketch](decision-plan-ahead-check.md) | darn · solid | T11<br>T8 | 6 | 1h<br>1h | loom, shed, stencil, fabric, board, report |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Ahead-Await and the DependencyAwait engine: park on a pending dependency, then merge the parent and set the aligned tip** | [`ahead-await-merge`](design-ahead-await-merge.md)<br>[Sketch](decision-ahead-await-merge.md) | darn · solid | T12 | 7 | 1h<br>1h | loom, shed, landing, drift, batten, report |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates** | [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)<br>[Sketch](decision-plan-ahead-plan-inputs.md) | darn · light | T13 | 8 | 1h<br>1h | loom, parsers, quarry, stencil |
| T22 | **A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass** | [`parked-run-state`](design-parked-run-state.md)<br>[Sketch](decision-parked-run-state.md) | darn · solid | T13<br>T19 | 9 | 1h<br>1h | shed, landing, fabric, loom, batten |

### Layer D (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review** | [`dependency-await-realign`](design-dependency-await-realign.md)<br>[Sketch](decision-dependency-await-realign.md) | darn · solid | T18<br>T22 | 10 | 1h<br>1h | loom, landing, drift, stencil |
| T24 | **The dobby frees a parked run's slot, session and window, and resumes it before new starts** | [`dobby-parked-runs`](design-dobby-parked-runs.md)<br>[Sketch](decision-dobby-parked-runs.md) | darn · solid | T22<br>T21 | 11 | 1h<br>1h | dobby, batten, hibernate, heddle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain** | [`plan-ahead-start`](design-plan-ahead-start.md)<br>[Sketch](decision-plan-ahead-start.md) | darn · light | T23<br>T24 | 12 | 1h<br>1h | dobby, shed, batten |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 3d · Owner `neve`

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 | 1 | 3d<br>4h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: Landlock and a seccomp connect supervisor](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 3d · Owner `neve`

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: kernel-attached sender identity, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 3d<br>3d | creel, cwd |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ruleset, connect filter, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 3d<br>3d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern |
| T15 | `draft` **The closed area's AppArmor fallback barrier, built only when the OSL-1046 probe fails** | [`area-apparmor-barrier`](design-area-apparmor-barrier.md)<br>[Sketch](decision-area-apparmor-barrier.md) | darn · solid | T14 |  | 3d<br>3d | process |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T15 |  | 3d<br>19h | termwindow, hibernate, batten, ide, deploy, reed |

## [P0 Root: entries under no project](project-root.md) (22)

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

### Running (9)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) | motif | Discussion-Burler-Fix | neve | 22h<br>1h | gate, process, hibernate, slack |
| T4 | **Gate run logs and the Go build cache get a retention bound** | [`gate-disk-retention`](design-gate-disk-retention.md) | darn · light | Code-Burler-Fix | neve | 3h<br>1h | gate, cleanup |
| T8 | **Board README: queue numbers only on startable tasks, and a settings section** | [`board-readme-views`](design-board-readme-views.md) | darn · light | halted · Code-Bouncer | neve | 4h<br>1h | board, config |
| T9 | **docs/overview.md opening and lym loom --help text are stale** | [`overview-and-loom-help-stale`](design-overview-and-loom-help-stale.md) | darn · docs | landing · Finalize | neve | 1h<br>18m | docs, loom |
| T11 | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | darn · solid | Code-Burler-Fix | neve | 3h<br>1h | loom, board, fabric |
| T19 | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | darn · light | Code-Burler-Fix | neve | 3h<br>1h | dobby, tender, batten |
| T20 | **darn: writer timeout stops a progressing session with no prior notice** | [`writer-timeout-notice`](design-writer-timeout-notice.md) | darn · light | landing · Finalize | neve | 1h<br>1h | darn, shuttle |
| T32 | **lym config beam refuses autonomy=unattended: a loader decodes it as bool** | [`config-beam-refuses-unattended`](design-config-beam-refuses-unattended.md) | darn · light | starting · Worktree-Create | neve | 1h<br>18m | config, dobby |
| T33 | **lym batten overview uses about 29% of a core while it runs** | [`overview-pane-cpu`](design-overview-pane-cpu.md) | darn · light | starting · Worktree-Create | neve | 7m<br>6m | batten |

### Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | T19<br>T32 | 5 | 16h<br>18m | dobby, config, orch, heddle |
| T29 | **Agent sessions build Go without -trimpath, so their compile checks share no cache** | [`agent-builds-trimpath`](design-agent-builds-trimpath.md) | darn · light | T4 | 13 | 31m<br>18m | shuttle, gate |
| T30 | **Gate tier runs get a low CPUWeight so the desktop wins the CPU across cgroups** | [`gate-runs-low-cpuweight-scope`](design-gate-runs-low-cpuweight-scope.md) | darn · solid | T4 | 14 | 1h<br>18m | gate, process, reed |
| T31 | **darn writer asks its parent to run a reported failure test, which the orch never does** | [`darn-asks-parent-for-test-run`](design-darn-asks-parent-for-test-run.md) | darn · light | T20 | 15 | 1h<br>18m | darn, stencil |

### Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Bench the Weaver tuning: start context, re-read tokens and test time per batch** | [`weaver-tuning-bench`](design-weaver-tuning-bench.md) | 1h<br>19m | weaver |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

### Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) |  | 15m<br>15m | docs |
| E2 |  | **Board README drops the queue number of a task an adopt hold holds** | [`readme-queue-adopt-hold`](design-readme-queue-adopt-hold.md) | T8 | 0m<br>0m | board |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 17h<br>2h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>23h | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 2h<br>46m | gate, fabric, loom |

### Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 1d<br>1h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>46m | shed, weaver |

### Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T6 | **Weaver tuning: Sonnet-first ladder, DAG batching, slim batch prompts, journal reads, own-package tests** | [`weaver-tuning`](design-weaver-tuning.md) | 2h<br>1h | weaver, stencil, gate |
