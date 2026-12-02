# Board

Rendered 2026-12-02 07:32 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **6** | **auto** | `8` |

Gate slots `2` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (5)

[`gate-time-down`](design-gate-time-down.md) · Age 1d · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Patterns and review rubrics ask for few broad tests, never one per case** | [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md) | darn | landing · Finalize | neve |  | 11h<br>11h | pattern, gate, testkit, stencil, burler, loom |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Finalize runs only tier2, which has no test result cache** | [`finalize-tier2-no-cache`](design-finalize-tier2-no-cache.md) | darn |  | 1 |  | 11h<br>11h | gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Cut the Go test packages over one minute to broad tests** | [`cut-slow-test-packages`](design-cut-slow-test-packages.md) | darn | T9 |  |  | 11h<br>11h | testkit |
| T15 | **The gate fails a Go test package over its 60 s time budget** | [`test-package-time-budget`](design-test-package-time-budget.md) | motif | T9 |  |  | 11h<br>11h | gate, testkit |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | T20<br>T26 |  |  | 15h<br>14h | gate |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (3)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time** | [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md)<br>[Sketch](decision-chase-idle-gate-overrun.md) | darn · light | Darn-Write | neve |  | 1d<br>1d | dobby, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section** | [`chase-precedence-ladder`](design-chase-precedence-ladder.md)<br>[Sketch](decision-chase-precedence-ladder.md) | darn · solid | T4 |  |  | 1d<br>1d | dobby, orch |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T5 |  | 1d<br>1d | dobby, board, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (10)

[`fabric-core`](design-fabric-core.md) · Age 5d · Owner `neve`

### Draft (10)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Engine broad tests, part 1: the shared rig, the lock interleaving tests, the unsupplied-seam test and the add, remove, checkout, detach, cleanup and prune flows** | [`fabric-tests-locks`](design-fabric-tests-locks.md)<br>[Sketch](decision-fabric-tests-locks.md) | darn · light | T17<br>T9 |  |  | 0m<br>0m | fabric, git |
| T3 | `draft` **Engine broad tests, part 2: the remaining flows, the destruction gate table, per-call trace2 directories and the cut to 60 tests** | [`fabric-tests-flows`](design-fabric-tests-flows.md)<br>[Sketch](decision-fabric-tests-flows.md) | darn · solid | T2 |  |  | 0m<br>0m | fabric |
| T6 | `draft` **Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair** | [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md)<br>[Sketch](decision-fabric-git-reads-typed.md) | darn · solid | T3 |  |  | 0m<br>0m | fabric, git |
| T18 | `draft` **The engine's remaining rules move into fabriccore as table rows over read facts** | [`fabric-core-last-rules`](design-fabric-core-last-rules.md)<br>[Sketch](decision-fabric-core-last-rules.md) | darn · light | T6 |  |  | 0m<br>0m | fabric |
| T19 | `draft` **One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile** | [`fabric-reader-first`](design-fabric-reader-first.md)<br>[Sketch](decision-fabric-reader-first.md) | darn · solid | T18 |  |  | 0m<br>0m | fabric, git |
| T21 | `draft` **The snapshot reader serves pull, push, commit, merge, handover, replay, bolt, anchor change, landing and the exported reads** | [`fabric-reader-rest`](design-fabric-reader-rest.md)<br>[Sketch](decision-fabric-reader-rest.md) | darn · solid | T19 |  |  | 0m<br>0m | fabric |
| T24 | `draft` **One runner registry per fabriccore action kind, with the ownership token store and the destructive runners in destroy.go, used by the first verbs** | [`fabric-runners-first`](design-fabric-runners-first.md)<br>[Sketch](decision-fabric-runners-first.md) | darn · solid | T21 |  |  | 0m<br>0m | fabric |
| T27 | `draft` **Every verb runs through the runner registry; runRule takes no runner map, and the engine runs git only through gitrepo outside destroy.go and housekeeping.go** | [`fabric-runners-rest`](design-fabric-runners-rest.md)<br>[Sketch](decision-fabric-runners-rest.md) | darn · solid | T24 |  |  | 0m<br>0m | fabric |
| T28 | `draft` **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | T27<br>T9<br>T22 |  |  | 0m<br>0m | fabric, pattern |
| T29 | `draft` **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 0m<br>0m | docs, fabric |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T13 | **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md)<br>[Sketch](decision-fabric-engine-redesign.md) |  | 19h<br>11h | fabric, pattern |

## [P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package](project-bug-wave-2026-12.md) (5)

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 16h · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.pull_request loses merge-in, and lym beam ready waits at the pull request under review** | [`beam-pull-request-modes`](design-beam-pull-request-modes.md) | darn | landing · Finalize | neve |  | 1d<br>16h | config, landing, batten |
| T23 | **Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings** | [`claude-account-followups`](design-claude-account-followups.md) | darn | landing · Finalize | neve |  | 20h<br>16h | claude, config, batten, board, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn | T39 |  |  | 22h<br>14h | gate, dotnet |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 1d<br>0m | fabric, batten, dobby |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | T20 |  |  | 22h<br>16h | gate |

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 5d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T22 |  |  | 5d<br>16h | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 5d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 5d<br>16h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 5d<br>16h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (7)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | landing · Finalize | neve |  | 2d<br>2d | gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A loaded farm stays connected, and a farm host runs tiers with its own parallel settings** | [`farm-silence-and-parallel`](design-farm-silence-and-parallel.md) | darn | T39 |  |  | 17h<br>11h | farm, gate |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39 |  |  | 2d<br>11h | docs, farm, gate, heddle |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>11h | farm, gate |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B6 |  | **Farm update refusals name a step that does not resend the update**<br>• Some update refusals tell the caller to start the farm again from its shortcut, which does not resend the update | [`farm-update-refusal-wording`](design-farm-update-refusal-wording.md) |  | 6m<br>6m | farm |
| B7 |  | **The farm update record keeps only one refused build**<br>• The farm server records a single refused build, so an earlier refusal is lost when another build is refused | [`farm-update-keeps-one-refusal`](design-farm-update-keeps-one-refusal.md) |  | 6m<br>6m | farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 14h<br>11h | farm, gate |

## [P0 Root: entries under no project](project-root.md) (34)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **areaengine.Scope is reached by no main package**<br>• Upkeep test flags internal/areaengine.Scope as dead production code | [`areaengine-scope-unreached`](design-areaengine-scope-unreached.md) | darn | landing · Finalize | neve |  | 12h<br>12h | creel, cwd |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve |  | 2d<br>1d |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  |  | 1d<br>22h | loom, dobby, batten, tender |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Bugs (10)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  |  | 1d<br>22h | testkit |
| B2 |  | **The arbiter and the orch both settle one Code-Review stop** | [`arbiter-orch-in-scope-race`](design-arbiter-orch-in-scope-race.md) |  |  | 13h<br>13h | loom |
| B3 |  | **Account choice forecasts use and paces sessions to fill each window by its reset**<br>• Replace hard window thresholds with a forecast from measured use per session, pacing sessions so each five-hour window ends near 80-90% at its reset | [`account-threshold-spreads-load`](design-account-threshold-spreads-load.md) | T23 |  | 11h<br>19m | claude |
| B4 |  | **An orch session runs on the account lym picks for its prime or beam**<br>• Orch launches and relaunches export CLAUDE_CONFIG_DIR from beam.account, and a verb moves a running orch to another account | [`orch-follows-beam-account`](design-orch-follows-beam-account.md) |  |  | 24m<br>24m | claude, orch, batten |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  |  | 1d<br>1d | loom |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  |  | 1d<br>1d | shuttle, pattern |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  |  | 1d<br>16h | termwindow, desktop |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  |  | 22h<br>22h | darn, shuttle, loom |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) |  |  | 16h<br>16h | heddle, codex |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) |  |  | 16h<br>16h | dobby |

### Enhancements (16)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 14h<br>14h | testkit |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  |  | 1d<br>1d | gate, landing |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 3d<br>16h | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  |  | 1d<br>1d | config, loom, weaver, webster |
| E5 |  | **Pick an auto account per fresh session, paced over its five-hour window** | [`account-five-hour-pacing`](design-account-five-hour-pacing.md) | T23 |  | 13h<br>13h | claude, dobby |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  |  | 22h<br>22h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  |  | 1d<br>1d | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  |  | 22h<br>22h | stencil, loom |
| E9 |  | **Let a config reinterpretation move a whole-entry pin forward to a new default** | [`reinterpret-forward-to-default`](design-reinterpret-forward-to-default.md) |  |  | 13h<br>13h | docs, config, pattern |
| E10 | L | **Report landed runs no gate verified** | [`unverified-completion-rate`](design-unverified-completion-rate.md) |  |  | 14h<br>14h | report, gate |
| E12 |  | **The board always shows the account a running task uses** | [`board-shows-picked-account`](design-board-shows-picked-account.md) |  |  | 13h<br>13h | board, claude |
| E13 |  | **Review lenses stop asking for a test row per branch** | [`lenses-broad-tests`](design-lenses-broad-tests.md) |  |  | 22m<br>22m | lenses |
| E14 |  | **lym runs only on named, numbered Claude accounts and logs each in with one verb**<br>• Drop the default login from lym, name accounts per hub and map names to machine account numbers, and add lym claude login | [`claude-accounts-named-no-default`](design-claude-accounts-named-no-default.md) |  |  | 5m<br>5m | claude, config |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  |  | 16h<br>16h | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  |  | 16h<br>16h | tools |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  |  | 16h<br>16h | board |

### Features (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) |  | 23h<br>19h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) |  | 1d<br>19h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>1d | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 22h<br>22h | fabric, shuttle |
