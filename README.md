# Board

Rendered 2026-12-02 09:41 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **3** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | off |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `account1` | 5h not reported · 7d 93% used, resets Dec 2 13:00 UTC, read 0m ago |
| `account2` | 5h 90% used, resets Dec 2 12:00 UTC, read 1m ago · 7d 48% used, resets Dec 2 16:00 UTC, read 1m ago |
| New worktree's account | `account1`: seven_day: 7% headroom, resets in 3h18m, 2.1%/h |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (2)

[`gate-time-down`](design-gate-time-down.md) · Age 1d · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | Code-Burler-Fix | neve |  | 17h<br>17h | gate |

### Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **The gate fails a Go test package over its 60 s time budget** | [`test-package-time-budget`](design-test-package-time-budget.md)<br>[Sketch](decision-test-package-time-budget.md) |  | 13h<br>1h | gate, testkit |

## [P2 Claude accounts: named accounts, forecast pacing, per-beam and per-task accounts, shown on the board](project-claude-accounts.md) (7)

`claude-accounts` · Age 4m · Owner `neve`

### Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B3 |  | **Account choice forecasts use and paces sessions to fill each window by its reset**<br>• Replace hard window thresholds with a forecast from measured use per session, pacing sessions so each five-hour window ends near 80-90% at its reset | [`account-threshold-spreads-load`](design-account-threshold-spreads-load.md) |  | 13h<br>4m | claude |
| B4 |  | **An orch session runs on the account lym picks for its prime or beam**<br>• Orch launches and relaunches export CLAUDE_CONFIG_DIR from beam.account, and a verb moves a running orch to another account | [`orch-follows-beam-account`](design-orch-follows-beam-account.md) |  | 2h<br>4m | claude, orch, batten |
| B8 |  | **A beam sets its orch's account and its tasks' account apart, both inherited**<br>• Two account settings per beam or project: its own orch session and the tasks under it, each inherited downward | [`task-account-not-inherited`](design-task-account-not-inherited.md) |  | 1h<br>4m | claude, config, batten |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Pick an auto account per fresh session, paced over its five-hour window** | [`account-five-hour-pacing`](design-account-five-hour-pacing.md) |  | 15h<br>4m | claude, dobby |
| E12 |  | **The board always shows the account a running task uses** | [`board-shows-picked-account`](design-board-shows-picked-account.md) |  | 15h<br>4m | board, claude |
| E14 |  | **lym runs only on named, numbered Claude accounts and logs each in with one verb**<br>• Drop the default login from lym, name accounts per hub and map names to machine account numbers, and add lym claude login | [`claude-accounts-named-no-default`](design-claude-accounts-named-no-default.md) |  | 2h<br>4m | claude, config, desktop |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) |  | 1d<br>4m | claude, batten |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 4d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) |  | 1d<br>1d | dobby, board, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (10)

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Engine broad tests, part 1: the shared rig, the lock interleaving tests, the unsupplied-seam test and the add, remove, checkout, detach, cleanup and prune flows** | [`fabric-tests-locks`](design-fabric-tests-locks.md)<br>[Sketch](decision-fabric-tests-locks.md) | darn · light | T17 |  |  | 2h<br>2h | fabric, git |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Engine broad tests, part 2: the remaining flows, the destruction gate table, per-call trace2 directories and the cut to 60 tests** | [`fabric-tests-flows`](design-fabric-tests-flows.md)<br>[Sketch](decision-fabric-tests-flows.md) | darn · solid | T2 |  |  | 2h<br>2h | fabric |

### Draft (8)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair** | [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md)<br>[Sketch](decision-fabric-git-reads-typed.md) | darn · solid | T3 |  |  | 2h<br>2h | fabric, git |
| T18 | `draft` **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T6 |  |  | 2h<br>2h | fabric |
| T19 | `draft` **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 2h<br>2h | fabric, git |
| T21 | `draft` **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 2h<br>2h | fabric |
| T24 | `draft` **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 2h<br>2h | fabric |
| T27 | `draft` **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 2h<br>2h | fabric |
| T28 | `draft` **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27 |  |  | 2h<br>2h | fabric, pattern |
| T29 | `draft` **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 2h<br>2h | docs, fabric |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (10)

[`fix-wave`](design-fix-wave.md) · Age 18h · Owner `neve`

### Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) | darn |  | 1 |  | 18h<br>4m | dobby |
| T12 | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) | darn |  | 2 |  | 1d<br>4m | loom |
| T13 | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) | darn |  | 3 |  | 1d<br>4m | shuttle, pattern |
| T15 | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) | darn |  | 4 |  | 1d<br>4m | termwindow, desktop |
| T20 | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) | darn |  | 5 |  | 18h<br>4m | heddle, codex |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 1d<br>2h | fabric, batten, dobby |

### Draft (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Land pushes before its deploy, and a Finalize halt names the log of the failure it judged** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn |  |  |  | 42m<br>4m | batten, landing, deploy, gate |
| T7 | `draft` **A running older build survives a newer build's config, and reinterpretation can move a pin to a new default** | [`config-version-skew`](design-config-version-skew.md) | darn |  |  |  | 15h<br>4m | config, gate, reconcile, docs, pattern |
| T8 | `draft` **One settler per Code-Review stop, and gate and fixer wait for the writer's recorded decision** | [`loom-stop-races`](design-loom-stop-races.md) | darn |  |  |  | 1d<br>4m | loom, darn, shuttle |
| T9 | `draft` **Raddle files fewer, larger parts, and review lenses stop asking for a test row per branch** | [`raddle-and-lens-cost`](design-raddle-and-lens-cost.md) | darn |  |  |  | 1d<br>4m | stencil, loom, lenses |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 6d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | Webster | neve |  | 5d<br>18h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 5d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 5d<br>18h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 5d<br>18h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (3)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Farm update refusals name a working way forward and keep each build; per-tier counts keyed to the farm**<br>• Two farm update refusal bugs and the per-farm tier_parallel override, in the farm server and the gate farm caller | [`farm-refusals-and-tier-counts`](design-farm-refusals-and-tier-counts.md) | darn | Code-Burler-Fix | neve |  | 2h<br>27m | farm, gate, config |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>13h | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 16h<br>13h | farm, gate |

## [P0 Root: entries under no project](project-root.md) (20)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve |  | 2d<br>2d |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  |  | 1d<br>1d | loom, dobby, batten, tender |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>1d | testkit |
| B2 |  | **Rename the implementer row Webster to Implement, showing the implementer beside it**<br>• The row shows Webster while Weaver runs it; one shared row name, the implementer shown beside it | [`implement-row-name`](design-implement-row-name.md) |  | 0m<br>0m | shed, loom, webster, weaver |

### Enhancements (10)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 17h<br>17h | testkit |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  |  | 1d<br>1d | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>18h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 1d<br>1d | config, loom, weaver, webster |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 1d<br>1d | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  |  | 1d<br>1d | webster |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) |  |  | 17h<br>17h | report, gate |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 18h<br>18h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  |  | 18h<br>18h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  |  | 18h<br>18h | board |

### Features (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) |  | 1d<br>21h | claude |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>1d | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 1d<br>1d | fabric, shuttle |
| F6 |  | **Heddle renders skills such as board-policy, with repository rules beside lym defaults**<br>• Move board-policy into heddle as a rendered skill so a hub keeps its own board rules, the motif rule first | [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md) |  | 15m<br>15m | heddle, orch, board |
| F7 |  | **Projects carry a lane, and the dobby keeps a fast-lane project running**<br>• A project lane field such as fast makes the dobby keep one run going per fast-lane project and tell the orch when one runs dry | [`project-lanes`](design-project-lanes.md) |  | 10m<br>10m | board, dobby |
