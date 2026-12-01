# Board

Rendered 2026-12-01 16:37 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Hub max runs |
| --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **5** | `8` |

Gate slots `2` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (6)

[`gate-time-down`](design-gate-time-down.md) · Age 23h · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize batch wait and its timing** | [`finalize-wait-and-timing`](design-finalize-wait-and-timing.md) | darn | Darn-Write | neve | 20m<br>15m | landing, report |
| T9 | **Card gate passes a card that breaks a repository-wide guard, found only at the batch gate** | [`card-gate-skips-repo-wide-guards`](design-card-gate-skips-repo-wide-guards.md) | darn | Darn-Write | neve | 7h<br>4h | gate, webster |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Run gates before Finalize over changed packages only** | [`gate-diff-own-packages`](design-gate-diff-own-packages.md) | darn | T9 |  | 8m<br>8m | gate, config |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | T20<br>T26 |  | 20m<br>3m | gate |

### Enhancements (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| E1 | L | **Gate reuses a pass of the same tree** | [`gate-reuse-same-tree`](design-gate-reuse-same-tree.md) | 0m<br>0m | gate, landing |
| E5 | L | **Changed paths pick review depth and gate scope** | [`risk-tier-by-paths`](design-risk-tier-by-paths.md) | 0m<br>0m | gate, burler, config |

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (2)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 2w · Owner `neve`

### Enhancements (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) | 0m<br>0m | report, gate |

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>4d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (5)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 3d · Owner `neve`

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included** | [`chase-arbiter-unsettled-halt`](design-chase-arbiter-unsettled-halt.md)<br>[Sketch](decision-chase-arbiter-unsettled-halt.md) | darn · light | T15<br>T24 |  | 23h<br>1h | dobby, shuttle, batten |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time** | [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md)<br>[Sketch](decision-chase-idle-gate-overrun.md) | darn · light | T3 |  | 23h<br>23h | dobby, batten |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section** | [`chase-precedence-ladder`](design-chase-precedence-ladder.md)<br>[Sketch](decision-chase-precedence-ladder.md) | darn · solid | T4 |  | 23h<br>23h | dobby, orch |

### Enhancements (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| E9 | L | **Hold a task after three failed runs** | [`cross-run-quarantine`](design-cross-run-quarantine.md) | 0m<br>0m | dobby, board |

### Features (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T5 | 1d<br>23h | dobby, board, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (2)

[`fabric-core`](design-fabric-core.md) · Age 4d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Collapse fabricengine scenario tests to one per action kind and flow shape** | [`fabric-engine-tests-collapse`](design-fabric-engine-tests-collapse.md) | darn | Darn-Write | neve | 2h<br>2h | fabric, testkit, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md) | motif | T6 |  | 4h<br>2h | fabric |

## [P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package](project-bug-wave-2026-12.md) (11)

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 1h · Owner `neve`

### Ready (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fixer and reviewer stencils close their red-check, throwaway-repository, records-git, merge-base and before-checkout gaps** | [`fixer-stencil-rules`](design-fixer-stencil-rules.md) | darn |  | 1 | 7h<br>1h | burler, stencil, process, webster |
| T15 | **Code-Bouncer escalations settle on one decision by the right decider, and a failed arbiter spawn is reported at once** | [`circling-decision-routes`](design-circling-decision-routes.md) | darn |  | 2 | 1d<br>1h | shed, stencil, loom, arbiter |
| T19 | **Drift halts that need no human: renamed tests followed, slow capture child retried and reaped, amend admitted while Darn-Write is stuck** | [`drift-halt-fixes`](design-drift-halt-fixes.md) | darn |  | 3 | 7h<br>1h | drift, darn |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Plan review checks cards against what governs them, and the plan fix loop escalates instead of spinning** | [`plan-review-loop`](design-plan-review-loop.md) | darn | T10<br>T15 |  | 7h<br>1h | burler, stencil, loom, config |
| T18 | **Webster report, record-batch and recover-batch accept what an agent writes and let a parent decision clear a failed batch** | [`webster-batch-recovery`](design-webster-batch-recovery.md) | darn | T9<br>T10 |  | 7h<br>1h | webster |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Config reconcile reports and migrates stale or misplaced beam values, and the board drops a moved key only once the prime holds it** | [`beam-config-migrate`](design-beam-config-migrate.md) | darn | T24 |  | 1d<br>1h | config, reconcile, board |

### Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.pull_request loses merge-in, and lym beam ready waits at the pull request under review** | [`beam-pull-request-modes`](design-beam-pull-request-modes.md) | darn | T24<br>T21 |  | 1d<br>1h | config, landing, batten |
| T23 | **Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings** | [`claude-account-followups`](design-claude-account-followups.md) | darn | T24<br>T21 |  | 5h<br>1h | claude, config, batten, board, gate |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T12<br>T21 |  | 1d<br>1h | fabric, batten, dobby |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn | T9<br>T39<br>T8 |  | 7h<br>8m | gate, dotnet |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | T20 |  | 7h<br>1h | gate |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 5d · Owner `neve`

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T6<br>T15<br>T13<br>T24<br>T22 |  | 5d<br>1h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 5d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **creel across an area: the creel root, the inside test, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid | Code-Burler-Fix | neve | 5d<br>23h | creel, cwd, pattern |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 5d<br>1h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  | 5d<br>1h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (5)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | Code-Burler-Fix | neve | 2d<br>2d | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 |  | 2d<br>2d | gate |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 2d<br>2d | gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 2d<br>2d | gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39 |  | 2d<br>2d | docs, heddle, gate |

## [P9 A board entry names the Claude account its run uses, inherited through the board's projects](project-claude-account-per-entry.md) (1)

[`claude-account-per-entry`](design-claude-account-per-entry.md) · Age 8h · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs** | [`project-chain-settings`](design-project-chain-settings.md)<br>[Sketch](decision-project-chain-settings.md) | darn · solid | T2 |  | 8h<br>15m | cwd, dobby, batten, board, pattern, landing, docs, heddle |

## [P0 Root: entries under no project](project-root.md) (25)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 1d<br>1d |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  | 1d<br>8h | loom, dobby, batten, tender |

### Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 1d<br>1d | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

### Bugs (8)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) | 1d<br>7h | testkit |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) | 1d<br>1d | loom |
| B8 |  | **The farm connection silence bound may drop a loaded farm and send calls local** | [`farm-silence-drops-loaded-farm`](design-farm-silence-drops-loaded-farm.md) | 2h<br>2h | gate |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) | 1d<br>1d | shuttle, pattern |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) | 21h<br>1h | termwindow, desktop |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) | 7h<br>7h | darn, shuttle, loom |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) | 1h<br>1h | heddle, codex |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) | 1h<br>1h | dobby |

### Enhancements (9)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) | 22h<br>20h | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) | 2d<br>1h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) | 1d<br>1d | config, loom, weaver, webster |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) | 8h<br>8h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) | 1d<br>23h | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) | 8h<br>8h | stencil, loom |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | 1h<br>1h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) | 1h<br>1h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) | 1h<br>1h | board |

### Features (4)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) | T24 | 8h<br>4h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) | T24 | 9h<br>4h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>22h | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 7h<br>7h | fabric, shuttle |
