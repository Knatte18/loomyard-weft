# Board

Rendered 2026-12-02 17:44 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **7** | **1** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on, listening at 0.0.0.0:45027 |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `account1` | 5h not reported · 7d 8% used, resets Dec 9 13:00 UTC, read 0m ago |
| `account2` | 5h 5% used, resets Dec 2 22:00 UTC, read 13m ago · 7d 1% used, resets Dec 9 16:00 UTC, read 13m ago |
| New worktree's account | `account2`: five_hour: 95% headroom, resets in 4h15m, 22.3%/h |
| Warning | the machine file holds the retired keys claude.registered_accounts, which read as absent; the accounts are registered with `lym claude account register <n>`; way forward: lym config claude --layer machine --unset registered_accounts |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (2)

[`gate-time-down`](design-gate-time-down.md) · Age 2d · Lane `fast` · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Keep each gate fixer episode's start, end, outcome and reason durably** | [`fixer-outcome-record`](design-fixer-outcome-record.md) | darn | T7 |  |  | 5h<br>4h | gate, report |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 1d<br>6h | gate, landing |

## [P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board](project-claude-accounts.md) (7)

`claude-accounts` · Age 8h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account** | [`account-letters`](design-account-letters.md)<br>[Sketch](decision-account-letters.md) | darn · light | landing · Finalize | neve |  | 5h<br>5h | claude, config, dobby, board, batten, shuttle, heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses** | [`account-task-account`](design-account-task-account.md)<br>[Sketch](decision-account-task-account.md) | darn · light | T20 |  |  | 5h<br>5h | dobby, cwd, board, claude, batten, config, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log** | [`account-usage-ledger`](design-account-usage-ledger.md)<br>[Sketch](decision-account-usage-ledger.md) | darn · light | T22 |  |  | 5h<br>5h | claude, cwd, shuttle, pattern |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show** | [`account-forecast`](design-account-forecast.md)<br>[Sketch](decision-account-forecast.md) | darn · light | T23 |  |  | 5h<br>4h | claude, batten, orch, board, cwd, shuttle |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T30 | **Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session** | [`account-pick-admission`](design-account-pick-admission.md)<br>[Sketch](decision-account-pick-admission.md) | darn · light | T26 |  |  | 5h<br>5h | claude, shuttle, dobby, batten, docs |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch** | [`account-orch`](design-account-orch.md)<br>[Sketch](decision-account-orch.md) | darn · light | T30<br>T7 |  |  | 5h<br>5h | orch, claude, shuttle |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries** | [`account-walk-letters`](design-account-walk-letters.md)<br>[Sketch](decision-account-walk-letters.md) | darn · solid | T31<br>T7 |  |  | 5h<br>5h | reconcile, dobby, board |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (5)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **An intake agent started by lym board intake start, issue author trust, and a board guard and outsider mark for the intake strand** | [`intake-agent-guard`](design-intake-agent-guard.md)<br>[Sketch](decision-intake-agent-guard.md) | darn · light | T20 |  |  | 43m<br>43m | board, git, shuttle, stencil, orch, cwd |
| T5 | `draft` **Under full autonomy the dobby starts intake on a timer, concludes the intake agent, and lists bug notes to the orch for triage** | [`dobby-intake-triage`](design-dobby-intake-triage.md)<br>[Sketch](decision-dobby-intake-triage.md) | darn · light | T1<br>T7 |  |  | 43m<br>43m | dobby, board, cwd |
| T8 | `draft` **One rolling event record per hub in Bolt, written by every board write and every replay loss** | [`hub-event-record`](design-hub-event-record.md)<br>[Sketch](decision-hub-event-record.md) | darn · solid | T5<br>T28 |  |  | 43m<br>43m | fabric, board, batten, dobby, report, cwd, testkit, pattern |
| T10 | `draft` **Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy** | [`hub-event-writers`](design-hub-event-writers.md)<br>[Sketch](decision-hub-event-writers.md) | darn · light | T8<br>T9 |  |  | 43m<br>43m | config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle |
| T11 | `draft` **lym report digest renders a span of the hub event record as a short summary grouped by entry** | [`hub-event-digest`](design-hub-event-digest.md)<br>[Sketch](decision-hub-event-digest.md) | darn · light | T8 |  |  | 43m<br>43m | report |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (7)

[`fabric-core`](design-fabric-core.md) · Age 5d · Lane `fast` · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T13 |  |  | 10h<br>5h | fabric |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 10h<br>10h | fabric, git |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 10h<br>10h | fabric |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 10h<br>10h | fabric |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 10h<br>10h | fabric |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27 |  |  | 10h<br>10h | fabric, pattern |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 10h<br>10h | docs, fabric |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (2)

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A running older build survives a newer build's config, and reinterpretation can move a pin to a new default** | [`config-version-skew`](design-config-version-skew.md) | darn | landing · Finalize | neve |  | 23h<br>5h | config, gate, reconcile, docs, pattern |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 2d<br>10h | fabric, batten, dobby |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 6d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 6d<br>1d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 6d<br>1d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 1d<br>6h | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (6)

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | darn · docs | Darn-Write | neve |  | 2d<br>56m | farm, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Each gate chooses where it runs: auto, local or farm** | [`gate-host-choice`](design-gate-host-choice.md) | darn · light |  |  |  | 26m<br>0m | gate, farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **A farm lease hosts the budget re-run of its own attempt** | [`farm-lease-budget-rerun`](design-farm-lease-budget-rerun.md) |  | 1h<br>1h | gate |
| E11 |  | **One script on Septim, and lym on Neve starts the farm over SSH** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 1d<br>51m | farm, gate |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Reach the Septim farm from away over a private network such as Tailscale**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) |  | 7h<br>7h | farm, docs |
| F8 |  | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) |  | 7h<br>7h | farm, dotnet |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) | darn · solid | landing · Finalize | neve |  | 8h<br>4h | heddle, orch, board |
| T13 | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) | darn · solid | landing · Finalize | neve |  | 1d<br>5h | fabric, shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Config modules motif and jacquard replace tapestry and loom.discussion, moved by a cross-module move table** | [`motif-jacquard-config`](design-motif-jacquard-config.md)<br>[Sketch](decision-motif-jacquard-config.md) | jacquard · solid | T7 |  |  | 4h<br>4h | config, reconcile, loom, profiles, fsutil, batten, board, shed, stencil, shuttle, weaver, docs, pattern |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | T30 |  |  | 1d<br>4h | claude, gate, testkit |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>52m | weaver |
| E6 |  | **Replay recorded GitHub answers in the PR-review verb tests**<br>• Swap pr-review-pair-verb tests hand-written GitHub answers for recordings from one approved tier3 run | [`prreview-github-recordings`](design-prreview-github-recordings.md) | T13 |  | 6m<br>6m | fabric, shuttle |
