# Board

Rendered 2026-12-01 10:44 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Hub max runs |
| --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **next** | **5** | `8` |

Gate slots `2` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (4)

[`gate-time-down`](design-gate-time-down.md) · Age 17h · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Make a dobby tick judge only the runs that changed** | [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md) | darn | halted · Code-Bouncer | neve | 15h<br>3h | dobby |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | darn · light | T28 |  | 22h<br>17h | fabric, testkit |
| T21 | **Draw the overview without judging the runs a second time** | [`overview-repeats-dobby-work`](design-overview-repeats-dobby-work.md) | darn | T18 |  | 15h<br>14h | batten |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: cut fabricengine tests serial tail** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T28<br>T8<br>T22 |  | 1d<br>14h | gate, fabric |

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 13d · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>4d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (4)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 3d · Owner `neve`

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included** | [`chase-arbiter-unsettled-halt`](design-chase-arbiter-unsettled-halt.md)<br>[Sketch](decision-chase-arbiter-unsettled-halt.md) | darn · light |  |  | 18h<br>18h | dobby, shuttle, batten |
| T4 | `draft` **The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time** | [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md)<br>[Sketch](decision-chase-idle-gate-overrun.md) | darn · light | T3 |  | 18h<br>18h | dobby, batten |
| T5 | `draft` **The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section** | [`chase-precedence-ladder`](design-chase-precedence-ladder.md)<br>[Sketch](decision-chase-precedence-ladder.md) | darn · solid | T4 |  | 18h<br>18h | dobby, orch |

### Features (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T5 | 18h<br>18h | dobby, board, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (2)

[`fabric-core`](design-fabric-core.md) · Age 4d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure** | [`fabric-core-records-guards`](design-fabric-core-records-guards.md)<br>[Sketch](decision-fabric-core-records-guards.md) | jacquard · solid | landing · Finalize | neve | 4d<br>2d | fabric, testkit, pattern, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **The fabric restructure grew fabric code instead of moving it** | [`fabric-core-net-code-growth`](design-fabric-core-net-code-growth.md) | darn | T28<br>T8 |  | 14h<br>14h | fabric, testkit |

## [P5 Tapestry chains plan the next task while the one before still builds](project-plan-ahead-chains.md) (0)

[`plan-ahead-chains`](design-plan-ahead-chains.md) · Age 2d · Owner `neve`

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 5d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid | T28 |  | 4d<br>2d | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 4d · Owner `neve`

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: the creel root, the inside test, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 4d<br>17h | creel, cwd, pattern |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 4d<br>17h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  | 4d<br>17h | termwindow, hibernate, batten, ide, deploy, reed |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (9)

[`gate-farm`](design-gate-farm.md) · Age 1d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop** | [`farm-runner-namespaces`](design-farm-runner-namespaces.md)<br>[Sketch](decision-farm-runner-namespaces.md) | darn · solid | landing · Finalize | neve | 1d<br>1d | gate |
| T35 | **The expected-finish chooser between the caller's slots and the farm's** | [`farm-chooser`](design-farm-chooser.md)<br>[Sketch](decision-farm-chooser.md) | darn · light | landing · Finalize | neve | 1d<br>1d | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **The farm runner's seccomp filter, core-dump limit and redirected environment** | [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)<br>[Sketch](decision-farm-runner-seccomp-env.md) | darn · solid | T19 |  | 1d<br>1d | gate, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **The farm server's start probes and lymfarm --probe** | [`farm-start-probes`](design-farm-start-probes.md)<br>[Sketch](decision-farm-start-probes.md) | darn · light | T20 |  | 1d<br>1d | gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | T34<br>T35 |  | 1d<br>1d | gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 |  | 1d<br>1d | gate |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 1d<br>1d | gate |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 1d<br>1d | gate |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39<br>T35 |  | 1d<br>1d | docs, heddle, gate |

## [P9 A board entry names the Claude account its run uses, inherited through the board's projects](project-claude-account-per-entry.md) (4)

[`claude-account-per-entry`](design-claude-account-per-entry.md) · Age 2h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Numbered Claude accounts, the most-quota-left pick, the account status line and the board entry's account field** | [`claude-numbered-accounts`](design-claude-numbered-accounts.md)<br>[Sketch](decision-claude-numbered-accounts.md) | darn · light | Code-Burler-Fix | neve | 2h<br>2h | claude, board, config, profiles |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **beam.account as a per-task setting, per-worktree account rows applied at every Claude launch, and lym claude account set and show** | [`account-rows-at-launch`](design-account-rows-at-launch.md)<br>[Sketch](decision-account-rows-at-launch.md) | darn · solid | T2 |  | 2h<br>2h | claude, shuttle, dobby, cwd, config |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait** | [`usage-limit-wait`](design-usage-limit-wait.md)<br>[Sketch](decision-usage-limit-wait.md) | darn · solid | T6<br>T18 |  | 2h<br>2h | shuttle, claude, shed, arbiter, dobby, gate, loom, batten |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs** | [`project-chain-settings`](design-project-chain-settings.md)<br>[Sketch](decision-project-chain-settings.md) | darn · solid | T2<br>T6<br>T11<br>T18 |  | 2h<br>2h | cwd, dobby, batten, board, pattern, landing, docs, heddle |

## [P0 Root: entries under no project](project-root.md) (53)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 1d<br>1d |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  | 19h<br>2h | loom, dobby, batten, tender |

### Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 1d<br>21h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

### Bugs (32)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>1h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) |  | 1d<br>1d | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) |  | 23h<br>23h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) |  | 22h<br>22h | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 22h<br>22h | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) |  | 22h<br>21h | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) |  | 22h<br>22h | config, board |
| B8 |  | **Card gate passes a card that breaks a repository-wide guard, found only at the batch gate** | [`card-gate-skips-repo-wide-guards`](design-card-gate-skips-repo-wide-guards.md) |  | 1h<br>1h | gate, webster |
| B9 |  | **A beam value left in the default file can still fail a config load** | [`default-beam-value-fails-load`](design-default-beam-value-fails-load.md) |  | 19h<br>19h | config |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 18h<br>18h | shuttle, pattern |
| B11 |  | **gate test: tier 2 is hard-wired as the tmux tier, so a non-Go hub's run agent cannot run one test of its own tier 2** | [`gate-tier2-hardwired-tmux-tier`](design-gate-tier2-hardwired-tmux-tier.md) |  | 1h<br>1h | gate, dotnet |
| B12 |  | **config: non-atomic config write may let a reader load template defaults mid-write** | [`config-write-non-atomic`](design-config-write-non-atomic.md) |  | 1h<br>1h | config |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  | 16h<br>16h | desktop, termwindow |
| B14 |  | **Fixer red-check rule lets a batched commit carry the deliberate code break** | [`redcheck-commit-carries-break`](design-redcheck-commit-carries-break.md) |  | 1h<br>1h | burler, stencil |
| B15 |  | **recover-batch still fails create-not-done after the parent recorded --drops-create** | [`recover-batch-drops-create-fails`](design-recover-batch-drops-create-fails.md) |  | 1h<br>1h | webster |
| B16 |  | **record-batch refuses a NEEDS_PARENT report with an unquoted need and drops the question** | [`record-batch-unquoted-need`](design-record-batch-unquoted-need.md) |  | 1h<br>1h | webster |
| B17 |  | **Autonomy rename left unattended in every worktree's beam.yaml** | [`autonomy-rename-worktrees`](design-autonomy-rename-worktrees.md) |  | 1h<br>1h | reconcile, config |
| B18 |  | **Arbiter never spawned for two review escalations after a deploy** | [`arbiter-not-spawned-after-deploy`](design-arbiter-not-spawned-after-deploy.md) |  | 1h<br>1h | arbiter |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  | 1h<br>1h | darn, shuttle, loom |
| B20 |  | **Drift-Recheck halts on a renamed test whose check the judge says still applies** | [`drift-recheck-renamed-test`](design-drift-recheck-renamed-test.md) |  | 1h<br>1h | drift |
| B21 |  | **Farm integration tests fall back to local under load** | [`farm-tests-fallback-under-load`](design-farm-tests-fallback-under-load.md) | T28 | 59m<br>16m | gate |
| B22 |  | **Plan review passes cards that misstate a file's contents or conflict with overview decisions and PATTERN files** | [`plan-review-card-vs-overview`](design-plan-review-card-vs-overview.md) |  | 1h<br>1h | loom, stencil, burler |
| B23 |  | **lym gate test: [Explicit] test cannot be selected under a tier filter** | [`gate-explicit-under-tier-filter`](design-gate-explicit-under-tier-filter.md) |  | 1h<br>1h | gate, dotnet |
| B24 |  | **Memory guard over-limit kill line does not say which processes held the memory** | [`memory-guard-kill-no-holders`](design-memory-guard-kill-no-holders.md) |  | 1h<br>1h | gate |
| B25 |  | **A decision record can assign a run a hub-wide config write that its task session is refused** | [`decision-assigns-hubwide-write`](design-decision-assigns-hubwide-write.md) |  | 1h<br>1h | config, loom |
| B26 |  | **Plan fix loop re-defers a carried finding the fixer cannot close** | [`plan-fix-loop-redefers-finding`](design-plan-fix-loop-redefers-finding.md) |  | 1h<br>1h | burler, loom |
| B27 |  | **gate: failure report cuts the findings list at seven lines** | [`gate-report-cuts-findings`](design-gate-report-cuts-findings.md) |  | 1h<br>1h | gate |
| B28 |  | **cold gate fixer: changed behaviour to satisfy a guard with a stale allowlist entry** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) |  | 1h<br>1h | gate |
| B29 |  | **implementer: test baseline taken from new code instead of the old-code run the card asked for** | [`implementer-baseline-new-code`](design-implementer-baseline-new-code.md) |  | 1h<br>1h | webster |
| B30 |  | **fabric remove after fabric checkout leaves the pair's own slug branch and records branches behind** | [`fabric-remove-leaves-branches`](design-fabric-remove-leaves-branches.md) |  | 1h<br>1h | fabric |
| B31 |  | **A config write can drain a live farm listener** | [`config-write-drains-farm`](design-config-write-drains-farm.md) |  | 16m<br>16m | config, gate |
| B32 |  | **gatecli tests exceed the 4 GB gate memory cap** | [`gatecli-tier1-memory-cap`](design-gatecli-tier1-memory-cap.md) |  | 16m<br>3m | gate |

### Enhancements (13)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 1d<br>15h | config, landing |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 16h<br>15h | gate, landing |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 2d<br>1d | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 18h<br>18h | config, loom, weaver, webster |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>2d | weaver, shed |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  | 2h<br>2h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 1d<br>18h | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  | 2h<br>2h | stencil, loom |
| E9 |  | **Review prompt: read a state's writer before a finding narrows when a hook acts on it** | [`review-prompt-read-state-writer`](design-review-prompt-read-state-writer.md) |  | 1h<br>1h | burler, stencil |
| E10 |  | **webster: implementer report cannot express a changed signature** | [`webster-report-changed-signature`](design-webster-report-changed-signature.md) |  | 1h<br>1h | webster |
| E11 |  | **Test-diff size goal unreachable under the plan's own keep list surfaces only in a code fix round** | [`test-size-goal-unreachable`](design-test-size-goal-unreachable.md) |  | 1h<br>1h | burler, stencil |
| E12 |  | **A mid-round parent ruling turns a plan burler fix round into a plan rewrite** | [`ruling-turns-fix-into-rewrite`](design-ruling-turns-fix-into-rewrite.md) |  | 1h<br>1h | burler, loom |
| E13 |  | **Dobby tick: one repository handle per listing, profiled** | [`dobby-tick-one-repo-handle`](design-dobby-tick-one-repo-handle.md) | T18 | 0m<br>0m | dobby, fabric |

### Features (4)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) | T24 | 2h<br>2h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) | T24 | 3h<br>2h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 2d<br>17h | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 1h<br>1h | fabric, shuttle |
