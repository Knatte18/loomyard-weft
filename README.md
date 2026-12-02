# Board

Rendered 2026-12-02 12:29 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **6** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | off |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `account1` | 5h not reported · 7d 98% used, resets Dec 2 13:00 UTC, read 1h ago |
| `account2` | 5h 33% used, resets Dec 2 17:00 UTC, read 0m ago · 7d 53% used, resets Dec 2 16:00 UTC, read 0m ago |
| New worktree's account | `account2`: five_hour: 42% headroom, resets in 4h31m, 9.3%/h |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (3)

[`gate-time-down`](design-gate-time-down.md) · Age 1d · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A budget-only gate result is never rerun, bisected or handed to a fixer, and every row gate halts on it** | [`budget-only-verdict-sites`](design-budget-only-verdict-sites.md)<br>[Sketch](decision-budget-only-verdict-sites.md) | darn · light | Code-Burler-Review | neve |  | 1h<br>1h | gate, landing, webster, weaver, loom |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The gate fails a touched Go test package over its time budget after one re-run, with hub-set exemptions** | [`budget-package-check`](design-budget-package-check.md)<br>[Sketch](decision-budget-package-check.md) | darn · light | T2 |  |  | 1h<br>1h | gate, pattern |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 1d<br>45m | gate, landing |

## [P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board](project-claude-accounts.md) (8)

`claude-accounts` · Age 2h · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A machine-wide Claude account registry, lym claude login and run, and one desktop launcher per registered account** | [`account-registry`](design-account-registry.md)<br>[Sketch](decision-account-registry.md) | darn · solid |  | 1 |  | 7m<br>7m | claude, cwd, shuttle, desktop |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account** | [`account-letters`](design-account-letters.md)<br>[Sketch](decision-account-letters.md) | darn · light | T3<br>T12 |  |  | 7m<br>7m | claude, config, dobby, board, batten, shuttle, heddle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses** | [`account-task-account`](design-account-task-account.md)<br>[Sketch](decision-account-task-account.md) | darn · light | T20 |  |  | 7m<br>7m | dobby, cwd, board, claude, batten, config, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log** | [`account-usage-ledger`](design-account-usage-ledger.md)<br>[Sketch](decision-account-usage-ledger.md) | darn · light | T22 |  |  | 7m<br>7m | claude, cwd, shuttle, pattern |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show** | [`account-forecast`](design-account-forecast.md)<br>[Sketch](decision-account-forecast.md) | darn · light | T23 |  |  | 7m<br>7m | claude, batten, orch, board, cwd, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) | darn · light | T26 |  |  | 7m<br>7m | claude, shuttle, dobby, batten, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T30<br>T7 |  |  | 7m<br>7m | orch, claude, shuttle |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31<br>T7 |  |  | 7m<br>7m | reconcile, dobby, board |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (2)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) |  | 1d<br>12m | dobby, board, orch |
| F2 |  | **One rolling event record per hub lists every action and choice in order, readable after a night away**<br>• A chronological file of what dobby, the orch and lym verbs did and chose, pruned by age, rendered by lym report digest --since | [`autonomy-digest`](design-autonomy-digest.md) |  | 11m<br>10m | dobby, orch, report |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (8)

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair** | [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md)<br>[Sketch](decision-fabric-git-reads-typed.md) | darn · solid | Code-Bouncer | neve |  | 4h<br>4h | fabric, git |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T6 |  |  | 4h<br>4h | fabric |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 4h<br>4h | fabric, git |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 4h<br>4h | fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 4h<br>4h | fabric |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 4h<br>4h | fabric |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27 |  |  | 4h<br>4h | fabric, pattern |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 4h<br>4h | docs, fabric |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (5)

[`fix-wave`](design-fix-wave.md) · Age 21h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Raddle files fewer, larger parts with risk dependencies and light darn parts; review lenses stop asking for a test row per branch** | [`raddle-and-lens-cost`](design-raddle-and-lens-cost.md) | darn | landing · Finalize | neve |  | 1d<br>53m | stencil, loom, lenses, profiles |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Land pushes before its deploy, and a Finalize halt names the log of the failure it judged** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn | T2 |  |  | 3h<br>20m | batten, landing, deploy, gate |
| T8 | **One settler per Code-Review stop, and gate and fixer wait for the writer's recorded decision** | [`loom-stop-races`](design-loom-stop-races.md) | darn | T2 |  |  | 1d<br>20m | loom, darn, shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A running older build survives a newer build's config, and reinterpretation can move a pin to a new default** | [`config-version-skew`](design-config-version-skew.md) | darn | T10 |  |  | 18h<br>20m | config, gate, reconcile, docs, pattern |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>4h | fabric, batten, dobby |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 6d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 6d<br>21h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 6d<br>21h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 21h<br>46m | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (4)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>16h | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 19h<br>16h | farm, gate |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Reach the Septim farm from away over a private network such as Tailscale**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) |  | 2h<br>2h | farm, docs |
| F8 |  | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) |  | 2h<br>2h | farm, dotnet |

## [P0 Root: entries under no project](project-root.md) (16)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Overview shows the implementer row's batches: cards, done, time, left**<br>• The overview shows each batch of Webster or Weaver with its cards, state, duration and how many remain | [`implementer-batch-progress`](design-implementer-batch-progress.md) | darn | Code-Burler-Fix | neve |  | 2h<br>53m | webster, weaver, cli |
| T12 | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) | darn · light | Code-Burler-Fix | neve |  | 21h<br>19m | board |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) | darn · light | T2 |  |  | 2d<br>19m | webster |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn | T8 |  |  | 1d<br>19m | loom, dobby, batten, tender |

### Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) | darn · solid | T25 |  |  | 1d<br>43m | fabric, shuttle |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Research: why darn writers hand a red gate to the fixer far more often**<br>• 78% of darn runs needed the gate fixer since 2026-11-25 against 50%; find the causes in 30 runs | [`darn-red-gate-rate`](design-darn-red-gate-rate.md) | darn · docs |  |  |  | 36m<br>18m | loom, gate |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Enhancements (7)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 19h<br>19h | testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>21h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 45m<br>45m | config, loom, weaver, webster |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 1d<br>1d | reed, testkit |
| E7 |  | **A very light jacquard: Opus medium planner with no plan review, then Weaver**<br>• A cheaper alternative to darn for settled designs: planner without plan review fork, Weaver implements | [`lean-jacquard`](design-lean-jacquard.md) |  |  | 35m<br>33m | loom, profiles, weaver |
| E8 |  | **Keep each gate fixer episode's start, end, outcome and reason durably** | [`fixer-outcome-record`](design-fixer-outcome-record.md) |  |  | 18m<br>18m | gate, report |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 21h<br>21h | claude, gate, testkit |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F6 |  | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) |  | 3h<br>3h | heddle, orch, board |
| F7 |  | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) |  | 2h<br>2h | board, dobby |
