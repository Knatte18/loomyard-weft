# Board

Rendered 2026-12-02 13:30 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **7** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | off |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `account1` | 5h not reported · 7d 2% used, resets Dec 9 13:00 UTC, read 0m ago |
| `account2` | 5h 100% used, resets Dec 2 17:00 UTC, read 17m ago · 7d 62% used, resets Dec 2 16:00 UTC, read 17m ago |
| New worktree's account | `account1`: seven_day: 88% headroom, resets in 167h29m, 0.5%/h |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (3)

[`gate-time-down`](design-gate-time-down.md) · Age 1d · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **The gate fails a touched Go test package over its time budget after one re-run, with hub-set exemptions** | [`budget-package-check`](design-budget-package-check.md)<br>[Sketch](decision-budget-package-check.md) | darn · light | Code-Burler-Fix | neve |  | 2h<br>2h | gate, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Keep each gate fixer episode's start, end, outcome and reason durably** | [`fixer-outcome-record`](design-fixer-outcome-record.md) | darn | T10<br>T7 |  |  | 1h<br>8m | gate, report |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 1d<br>1h | gate, landing |

## [P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board](project-claude-accounts.md) (8)

`claude-accounts` · Age 3h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A machine-wide Claude account registry, lym claude login and run, and one desktop launcher per registered account** | [`account-registry`](design-account-registry.md)<br>[Sketch](decision-account-registry.md) | darn · solid | landing · Finalize | neve |  | 1h<br>1h | claude, cwd, shuttle, desktop |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account** | [`account-letters`](design-account-letters.md)<br>[Sketch](decision-account-letters.md) | darn · light | T3 |  |  | 1h<br>1h | claude, config, dobby, board, batten, shuttle, heddle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses** | [`account-task-account`](design-account-task-account.md)<br>[Sketch](decision-account-task-account.md) | darn · light | T20 |  |  | 1h<br>1h | dobby, cwd, board, claude, batten, config, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log** | [`account-usage-ledger`](design-account-usage-ledger.md)<br>[Sketch](decision-account-usage-ledger.md) | darn · light | T22 |  |  | 1h<br>1h | claude, cwd, shuttle, pattern |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show** | [`account-forecast`](design-account-forecast.md)<br>[Sketch](decision-account-forecast.md) | darn · light | T23 |  |  | 1h<br>18m | claude, batten, orch, board, cwd, shuttle |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) | darn · light | T26 |  |  | 1h<br>1h | claude, shuttle, dobby, batten, docs |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T30<br>T7 |  |  | 1h<br>1h | orch, claude, shuttle |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31<br>T7 |  |  | 1h<br>1h | reconcile, dobby, board |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Automatic intake and bug triage under full autonomy, and one rolling event record per hub**<br>• Dobby runs intake on a timer, the orch bundles bug notes, and every action and choice lands in order in one hub record | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | motif | Discussion-Burler-Fix | neve |  | 1d<br>55m | dobby, board, orch, report |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (7)

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T13 |  |  | 5h<br>56m | fabric |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 5h<br>5h | fabric, git |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 5h<br>5h | fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 5h<br>5h | fabric |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 5h<br>5h | fabric |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27 |  |  | 5h<br>5h | fabric, pattern |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 5h<br>5h | docs, fabric |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (4)

[`fix-wave`](design-fix-wave.md) · Age 22h · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Land pushes before its deploy, and a Finalize halt names the log of the failure it judged** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn | landing · Finalize | neve |  | 4h<br>1h | batten, landing, deploy, gate |
| T8 | **One settler per Code-Review stop, and gate and fixer wait for the writer's recorded decision** | [`loom-stop-races`](design-loom-stop-races.md) | darn | landing · Finalize | neve |  | 1d<br>1h | loom, darn, shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A running older build survives a newer build's config, and reinterpretation can move a pin to a new default** | [`config-version-skew`](design-config-version-skew.md) | darn | T10 |  |  | 19h<br>1h | config, gate, reconcile, docs, pattern |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>5h | fabric, batten, dobby |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 6d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 6d<br>22h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 6d<br>22h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 22h<br>1h | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (4)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>17h | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 20h<br>17h | farm, gate |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Reach the Septim farm from away over a private network such as Tailscale**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) |  | 3h<br>3h | farm, docs |
| F8 |  | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) |  | 3h<br>3h | farm, dotnet |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) | darn · light | landing · Finalize | neve |  | 2d<br>1h | webster |
| T13 | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) | darn · solid | Darn-Write | neve |  | 1d<br>56m | fabric, shuttle |

### Ready (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) | darn |  | 1 |  | 1d<br>8m | reed, testkit |
| T9 | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) | darn · solid |  | 2 |  | 4h<br>8m | heddle, orch, board |
| T12 | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) | darn · light |  | 3 |  | 3h<br>3m | board, dobby |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn | T8 |  |  | 1d<br>1h | loom, dobby, batten, tender |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | T30 |  |  | 22h<br>0m | claude, gate, testkit |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | `draft` **Config modules motif and jacquard replace tapestry and loom.discussion, moved by a cross-module move table** | [`motif-jacquard-config`](design-motif-jacquard-config.md)<br>[Sketch](decision-motif-jacquard-config.md) | jacquard · solid | T7<br>T3<br>T5<br>T8 |  |  | 0m<br>0m | config, reconcile, loom, profiles, fsutil, batten, board, shed, stencil, shuttle, weaver, docs, pattern |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 20h<br>20h | testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>22h | weaver |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md)<br>[Sketch](decision-recipe-config-by-recipe.md) |  | 1h<br>12m | config, loom, weaver, webster |
