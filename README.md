# Board

Rendered 2026-11-30 12:52 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Hub max runs |
| --- | --- | --- | --- | --- | --- |
| P0 | **full** | _off_ (hub-wide) | **next** | **6** | `8` |

Gate slots `3` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 13d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>3d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Full autonomy: a periodic dobby check finds stuck runs, takes in issues and triages bugs** | [`full-autonomy-dobby-check`](design-full-autonomy-dobby-check.md) | motif | Discussion-Burler-Fix | neve | 2d<br>58m | dobby, board, orch, creel, arbiter, shed |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (3)

[`fabric-core`](design-fabric-core.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | halted · Code-Bouncer | neve | 3d<br>1d | fabric, testkit, shed, stencil, board, heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 |  | 3d<br>1d | fabric, testkit, ide, batten, heddle, reconcile, shed |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 |  | 3d<br>1d | fabric, testkit, pattern, docs |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (4)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **A parked run: runfsm's Parked state, its reads, the goto admission and the --resume-parked pass** | [`parked-run-state`](design-parked-run-state.md)<br>[Sketch](decision-parked-run-state.md) | darn · solid | Code-Burler-Review | neve | 23h<br>23h | shed, landing, fabric, loom, batten |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Dependency-Await re-captures drift, runs the gate and the ahead-align fixer, records within a cap and reroutes to Plan-Review** | [`dependency-await-realign`](design-dependency-await-realign.md)<br>[Sketch](decision-dependency-await-realign.md) | darn · solid | T22 |  | 23h<br>23h | loom, landing, drift, stencil |
| T24 | **The dobby frees a parked run's slot, session and window, and resumes it before new starts** | [`dobby-parked-runs`](design-dobby-parked-runs.md)<br>[Sketch](decision-dobby-parked-runs.md) | darn · solid | T22 |  | 23h<br>1h | dobby, batten, hibernate, heddle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **The dobby starts a jacquard task ahead of a dependency whose plan is approved, one parked run per chain** | [`plan-ahead-start`](design-plan-ahead-start.md)<br>[Sketch](decision-plan-ahead-start.md) | darn · light | T23<br>T24 |  | 23h<br>23h | dobby, shed, batten |

### Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T18 | **Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates** | [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)<br>[Sketch](decision-plan-ahead-plan-inputs.md) | 23h<br>23h | loom, parsers, quarry, stencil |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 4d · Owner `neve`

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 |  | 4d<br>1d | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: Landlock and a seccomp connect supervisor](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 4d · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Rewrite the closed area records for Landlock ABI 9** | [`closed-area-on-landlock-abi9`](design-closed-area-on-landlock-abi9.md) | motif |  | 1 | 3h<br>58m | docs |

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: kernel-attached sender identity, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 4d<br>4d | creel, cwd |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ruleset, connect filter, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 4d<br>4d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern |
| T15 | `draft` **The closed area's AppArmor fallback barrier, built only when the OSL-1046 probe fails** | [`area-apparmor-barrier`](design-area-apparmor-barrier.md)<br>[Sketch](decision-area-apparmor-barrier.md) | darn · solid | T14 |  | 4d<br>4d | process |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T15 |  | 4d<br>1d | termwindow, hibernate, batten, ide, deploy, reed |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (10)

[`gate-farm`](design-gate-farm.md) · Age 21h · Owner `neve`

### Draft (10)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records** | [`farm-tier-run`](design-farm-tier-run.md)<br>[Sketch](decision-farm-tier-run.md) | jacquard · solid |  |  | 21h<br>21h | gate, git, reconcile |
| T19 | `draft` **The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop** | [`farm-runner-namespaces`](design-farm-runner-namespaces.md)<br>[Sketch](decision-farm-runner-namespaces.md) | darn · solid | T9 |  | 21h<br>21h | gate |
| T20 | `draft` **The farm runner's seccomp filter, core-dump limit and redirected environment** | [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)<br>[Sketch](decision-farm-runner-seccomp-env.md) | darn · solid | T19 |  | 21h<br>21h | gate, pattern |
| T34 | `draft` **The farm server's start probes and lymfarm --probe** | [`farm-start-probes`](design-farm-start-probes.md)<br>[Sketch](decision-farm-start-probes.md) | darn · light | T20 |  | 21h<br>21h | gate |
| T35 | `draft` **The expected-finish chooser between the caller's slots and the farm's** | [`farm-chooser`](design-farm-chooser.md)<br>[Sketch](decision-farm-chooser.md) | darn · light | T9 |  | 21h<br>21h | gate |
| T36 | `draft` **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | T34<br>T35 |  | 21h<br>21h | gate |
| T37 | `draft` **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 |  | 21h<br>21h | gate |
| T38 | `draft` **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 21h<br>21h | gate |
| T39 | `draft` **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 21h<br>21h | gate |
| T40 | `draft` **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39<br>T35 |  | 21h<br>21h | docs, heddle, gate |

## [P0 Root: entries under no project](project-root.md) (22)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **P0 holds the hub value of beam settings, no separate hub default** | [`p0-is-the-hub-beam-value`](design-p0-is-the-hub-beam-value.md) | darn · solid | landing · Finalize | neve | 3h<br>1h | config, reconcile, board |
| T4 | **The tapestry implementer comment still names webster as the only value** | [`weaver-selectable-implementer`](design-weaver-selectable-implementer.md) | darn · speed | Darn-Write | neve | 2h<br>2h | weaver, loom, config |
| T11 | **Bench the tuned Weaver again, with a review of the result** | [`weaver-bench-quality-review`](design-weaver-bench-quality-review.md) | darn · docs | starting · Worktree-Create | neve | 2h<br>58m | weaver, report |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 6h<br>4h |  |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Window placement overfills a desktop, leaves windows untiled and skips a desktop with room** | [`kwinplace-overfull-loose-windows`](design-kwinplace-overfull-loose-windows.md) | darn · solid |  | 2 | 1h<br>58m | desktop, termwindow |
| T8 | **board-policy skill still says tasks run loom unless the operator names darn** | [`board-policy-darn-default`](design-board-policy-darn-default.md) | darn · docs |  | 3 | 0m<br>0m | stencil |

### Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | 2h<br>2h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

### Bugs (7)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 2h<br>58m | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) |  | 3h<br>3h | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) |  | 1h<br>1h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) |  | 30m<br>30m | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 21m<br>21m | loom |
| B6 |  | **circling continue --in-scope records a continue with another finding in scope after refusing** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) |  | 11m<br>8m | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) | T1 | 9m<br>9m | config, board |

### Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 2h<br>2h | config, landing |
| E2 |  | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | T26 | 40m<br>40m | fabric, testkit |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>22h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>1d | weaver, shed |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 2h<br>1h | webster |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 1d<br>23h | gate, fabric, loom |

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 2d<br>23h | shed, weaver |

### Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T6 | **Why darn runs take longer week by week** | [`darn-slowdown-study`](design-darn-slowdown-study.md) | 42m<br>42m | darn, gate |
