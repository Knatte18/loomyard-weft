# Board

Rendered 2026-11-29 12:07 UTC; every age below is as of then.
Prime owner: `neve`.

Hub-wide default: autonomy `on` · PR setting `off`.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 12d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>2d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (2)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The arbiter takes budget escalations, and nothing lands a round with an open blocking finding unattended** | [`arbiter-budget-escalations-task`](design-arbiter-budget-escalations-task.md) | darn · solid | landing · Finalize | neve | 2h<br>2h | arbiter, shed, loom, burler |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The orch role texts gain the unattended level's rules and the glossary names the level** | [`orch-unattended-rules`](design-orch-unattended-rules.md)<br>[Sketch](decision-orch-unattended-rules.md) | darn · docs | T5 | 5 | 1d<br>2h | orch, heddle |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (4)

[`fabric-core`](design-fabric-core.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric core: merge-in, mid-merge, handover, takeover, integrate, task patch and discard move to the core** | [`fabric-core-merge-landing`](design-fabric-core-merge-landing.md)<br>[Sketch](decision-fabric-core-merge-landing.md) | tapestry · solid | Code-Burler-Fix | neve | 2d<br>2d | fabric, testkit, shed, batten, landing |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric** | [`fabric-core-pull-replay`](design-fabric-core-pull-replay.md)<br>[Sketch](decision-fabric-core-pull-replay.md) | jacquard · solid | T25 | 2 | 2d<br>1h | fabric, testkit, shed, stencil, board, heddle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut** | [`fabric-core-add-clone`](design-fabric-core-add-clone.md)<br>[Sketch](decision-fabric-core-add-clone.md) | jacquard · solid | T26 | 3 | 2d<br>1h | fabric, testkit, ide, batten, heddle, reconcile, shed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | T27 | 4 | 2d<br>1h | fabric, testkit, pattern, docs |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (1)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 1d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A dependent task plans ahead from its dependency's record and plan, and waits only to build** | [`pipelined-chain-planning`](design-pipelined-chain-planning.md)<br>[Sketch](decision-pipelined-chain-planning.md) | raddle | T5<br>T25<br>T11 | 9 | 1d<br>41m | loom, batten, shed |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 3d · Owner `neve`

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 | 1 | 3d<br>1h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: Landlock and a seccomp connect supervisor](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 3d · Owner `neve`

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: kernel-attached sender identity, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 3d<br>3d | creel, cwd |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ruleset, connect filter, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 3d<br>3d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern |
| T15 | `draft` **The closed area's AppArmor fallback barrier, built only when the OSL-1046 probe fails** | [`area-apparmor-barrier`](design-area-apparmor-barrier.md)<br>[Sketch](decision-area-apparmor-barrier.md) | darn · solid | T14 |  | 3d<br>3d | process |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T15 |  | 3d<br>17h | termwindow, hibernate, batten, ide, deploy, reed |

## [P0 Root: entries under no project](project-root.md) (29)

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Bench gate tier1 and tier2 on Septim with all cores and honest warm runs** | [`septim-gate-bench`](design-septim-gate-bench.md) | darn · docs | Darn-Write | neve | 9m<br>9m | gate |
| T8 | **machinecli start tests drive the real kwinplace.Spawn through a recording wrapper** | [`machinecli-real-kwinplace-test`](design-machinecli-real-kwinplace-test.md) | darn · light | Code-Burler-Fix | neve | 18h<br>1h | testkit, termwindow |
| T9 | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) | motif | Discussion-Burler-Review | neve | 18h<br>1h | testkit |
| T10 | **Study: which hub and beam settings the Bolt README should show** | [`bolt-readme-settings-study`](design-bolt-readme-settings-study.md) | darn · docs | landing · Finalize | neve | 1h<br>1h | board, config |
| T11 | **Run watch sends one line per normal landing, not two** | [`run-watch-quiet-landings`](design-run-watch-quiet-landings.md) | darn · light | landing · Finalize | neve | 14h<br>5h | dobby |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Bring the repository README up to date** | [`readme-refresh-module-layers`](design-readme-refresh-module-layers.md) | darn · docs |  | 7 | 1h<br>1h | docs |
| T13 | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) | darn · light |  | 8 | 5h<br>1h | testkit, landing |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | darn · light | T11 | 6 | 20h<br>5h | dobby |

### Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Read the Septim gate farm study and decide each mode** | [`septim-farm-followup`](design-septim-farm-followup.md) | 18h<br>18h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

### Bugs (3)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | 1h<br>1h | dobby, tender, batten |
| B2 |  | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | 57m<br>50m | loom, board, fabric |
| B3 |  | **Test runs write hundreds of dash core dumps a day** | [`tests-dump-core-files`](design-tests-dump-core-files.md) | 11m<br>11m | gate, testkit |

### Enhancements (13)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **The board README shows a queue number only on a task that can start** | [`readme-queue-number-ready-only`](design-readme-queue-number-ready-only.md) |  | 1h<br>1h | board |
| E2 |  | **Gate run logs under Bolt are kept forever** | [`gate-runs-retention`](design-gate-runs-retention.md) |  | 1h<br>1h | gate, cleanup |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 14h<br>17m | weaver |
| E4 |  | **The Go build cache grows by about 130 GB a day under the gates** | [`go-build-cache-bound`](design-go-build-cache-bound.md) |  | 1h<br>1h | gate, cleanup |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>20h | weaver, shed |
| E6 |  | **A Weaver batch reads only its own slice of the plan and record** | [`weaver-batch-reads-own-slice`](design-weaver-batch-reads-own-slice.md) |  | 35m<br>35m | weaver, stencil |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | T38 | 14h<br>14h | dobby, config, orch, heddle |
| E8 |  | **Weaver default ladder starts at sonnet medium, no Haiku** | [`weaver-ladder-sonnet-first`](design-weaver-ladder-sonnet-first.md) |  | 34m<br>33m | weaver |
| E9 |  | **Weaver batches cards by shared files across the card DAG, not only in a row** | [`weaver-dag-batching`](design-weaver-dag-batching.md) |  | 30m<br>30m | weaver |
| E10 |  | **A Weaver batch passes on what it found in the code, so the next one reads less again** | [`weaver-journal-carries-reads`](design-weaver-journal-carries-reads.md) |  | 30m<br>30m | weaver, stencil |
| E11 |  | **A Weaver batch tests only the packages its cards change** | [`weaver-batch-tests-own-packages`](design-weaver-batch-tests-own-packages.md) |  | 30m<br>30m | weaver, gate |
| E12 |  | **Gate test runs at low CPU priority so the desktop stays responsive** | [`gate-runs-at-low-priority`](design-gate-runs-at-low-priority.md) |  | 11m<br>11m | gate, process |
| E13 |  | **The Bolt README shows the settings an operator acts on, per beam** | [`bolt-readme-settings-section`](design-bolt-readme-settings-section.md) |  | 9m<br>9m | board, config |

### Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | T38 | 1d<br>1d | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 1d<br>17m | shed, weaver |
| F5 |  | **Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) |  | 20h<br>4m | gate, process, hibernate, slack |
