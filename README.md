# Board

Rendered 2026-12-01 15:03 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Hub max runs |
| --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | **off** | **5** | `8` |

Gate slots `2` · Default recipe `darn` · Default profiles: darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid`

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Cut gate, test and verify time](project-gate-time-down.md) (4)

[`gate-time-down`](design-gate-time-down.md) · Age 21h · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **gatecli tests stay under the gate memory cap and keep their farm host under load** | [`gatecli-tests-memory-farm`](design-gatecli-tests-memory-farm.md) | darn | landing · Finalize | neve | 5h<br>2h | gate |
| T10 | **Gate wall time is one package long: cut fabricengine tests serial tail** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | landing · Finalize | neve | 2d<br>18h | gate, fabric |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Study why Finalize took about 45 minutes a run on 2026-12-01** | [`finalize-time-study`](design-finalize-time-study.md) | darn · docs |  | 1 | 2h<br>2h | gate, landing |
| T9 | **Card gate passes a card that breaks a repository-wide guard, found only at the batch gate** | [`card-gate-skips-repo-wide-guards`](design-card-gate-skips-repo-wide-guards.md) | darn |  | 2 | 6h<br>2h | gate, webster |

## [P2 Ideas borrowed from comparable agent orchestrators](project-borrowed-orchestrator-ideas.md) (1)

[`borrowed-orchestrator-ideas`](design-borrowed-orchestrator-ideas.md) · Age 2w · Owner `neve`

### Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F17 |  | **Remaining leads from the survey of comparable agent orchestrators (Oct 2026)** | [`orchestrator-survey-ideas`](design-orchestrator-survey-ideas.md) | 6w<br>4d | burler, shed, orch, quarry, report |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (4)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 3d · Owner `neve`

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **The dobby chases an arbiter left without a driver and a halt with no settling action, batten-row halts included** | [`chase-arbiter-unsettled-halt`](design-chase-arbiter-unsettled-halt.md)<br>[Sketch](decision-chase-arbiter-unsettled-halt.md) | darn · light |  |  | 22h<br>22h | dobby, shuttle, batten |
| T4 | `draft` **The dobby chases idle agents with no recorded wait, a gate or verify past its budget and a row that overran its usual time** | [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md)<br>[Sketch](decision-chase-idle-gate-overrun.md) | darn · light | T3 |  | 22h<br>22h | dobby, batten |
| T5 | `draft` **The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section** | [`chase-precedence-ladder`](design-chase-precedence-ladder.md)<br>[Sketch](decision-chase-precedence-ladder.md) | darn · solid | T4 |  | 22h<br>22h | dobby, orch |

### Features (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Automatic intake and bug triage under full autonomy** | [`intake-under-full-autonomy`](design-intake-under-full-autonomy.md) | T5 | 23h<br>22h | dobby, board, orch |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (2)

[`fabric-core`](design-fabric-core.md) · Age 4d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Collapse fabricengine scenario tests to one per action kind and flow shape** | [`fabric-engine-tests-collapse`](design-fabric-engine-tests-collapse.md) | darn | T10 |  | 30m<br>27m | fabric, testkit, gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size** | [`fabric-engine-redesign`](design-fabric-engine-redesign.md) | motif | T6 |  | 2h<br>26m | fabric |

## [P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package](project-bug-wave-2026-12.md) (0)

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 1m · Owner `neve`

## [P6 Intake motifs: run watch, landed records, closed area](project-intake-motifs.md) (1)

`intake-motifs` · Age 5d · Owner `neve`

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Keep each landed run's findings, asks and fixer reports in its archive tag, with an index row and lym report landed** | [`keep-landed-run-records`](design-keep-landed-run-records.md)<br>[Sketch](decision-keep-landed-run-records.md) | jacquard · solid |  |  | 5d<br>2d | landing, fabric, report, loom, burler, shed, cwd, git, testkit, pattern |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 5d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **creel across an area: the creel root, the inside test, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid | Darn-Write | neve | 5d<br>22h | creel, cwd, pattern |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 5d<br>22h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  | 5d<br>22h | termwindow, hibernate, batten, ide, deploy, reed |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (5)

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | Darn-Write | neve | 2d<br>2d | gate |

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

## [P9 A board entry names the Claude account its run uses, inherited through the board's projects](project-claude-account-per-entry.md) (2)

[`claude-account-per-entry`](design-claude-account-per-entry.md) · Age 6h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait** | [`usage-limit-wait`](design-usage-limit-wait.md)<br>[Sketch](decision-usage-limit-wait.md) | darn · solid | Code-Burler-Fix | neve | 6h<br>6h | shuttle, claude, shed, arbiter, dobby, gate, loom, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs** | [`project-chain-settings`](design-project-chain-settings.md)<br>[Sketch](decision-project-chain-settings.md) | darn · solid | T11 |  | 6h<br>6h | cwd, dobby, batten, board, pattern, landing, docs, heddle |

## [P0 Root: entries under no project](project-root.md) (67)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 1d<br>1d |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run** | [`parked-run-gaps`](design-parked-run-gaps.md) | darn |  |  | 23h<br>6h | loom, dobby, batten, tender |

### Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 1d<br>1d | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

### Bugs (38)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 1d<br>5h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) |  | 1d<br>1d | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) |  | 1d<br>1d | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) |  | 1d<br>1d | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 1d<br>1d | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) |  | 1d<br>1d | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) |  | 1d<br>1d | config, board |
| B8 |  | **The farm connection silence bound may drop a loaded farm and send calls local** | [`farm-silence-drops-loaded-farm`](design-farm-silence-drops-loaded-farm.md) |  | 33m<br>33m | gate |
| B9 |  | **A beam value left in the default file can still fail a config load** | [`default-beam-value-fails-load`](design-default-beam-value-fails-load.md) |  | 23h<br>23h | config |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 22h<br>22h | shuttle, pattern |
| B11 |  | **gate test: tier 2 is hard-wired as the tmux tier, so a non-Go hub's run agent cannot run one test of its own tier 2** | [`gate-tier2-hardwired-tmux-tier`](design-gate-tier2-hardwired-tmux-tier.md) |  | 6h<br>6h | gate, dotnet |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) |  | 20h<br>6m | termwindow, desktop |
| B14 |  | **Fixer red-check rule lets a batched commit carry the deliberate code break** | [`redcheck-commit-carries-break`](design-redcheck-commit-carries-break.md) |  | 6h<br>5h | burler, stencil |
| B15 |  | **recover-batch still fails create-not-done after the parent recorded --drops-create** | [`recover-batch-drops-create-fails`](design-recover-batch-drops-create-fails.md) |  | 6h<br>5h | webster |
| B16 |  | **record-batch refuses a NEEDS_PARENT report with an unquoted need and drops the question** | [`record-batch-unquoted-need`](design-record-batch-unquoted-need.md) |  | 6h<br>6h | webster |
| B17 |  | **Autonomy rename left unattended in every worktree's beam.yaml** | [`autonomy-rename-worktrees`](design-autonomy-rename-worktrees.md) |  | 6h<br>6h | reconcile, config |
| B18 |  | **Arbiter never spawned for two review escalations after a deploy** | [`arbiter-not-spawned-after-deploy`](design-arbiter-not-spawned-after-deploy.md) |  | 6h<br>6h | arbiter |
| B19 |  | **Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit** | [`gate-fixer-overlaps-writer`](design-gate-fixer-overlaps-writer.md) |  | 6h<br>6h | darn, shuttle, loom |
| B20 |  | **Drift-Recheck halts on a renamed test whose check the judge says still applies** | [`drift-recheck-renamed-test`](design-drift-recheck-renamed-test.md) |  | 6h<br>6h | drift |
| B21 |  | **lym beam ready merges the beam PR at once, even when the parent's pull_request is review** | [`beam-ready-merges-at-once`](design-beam-ready-merges-at-once.md) |  | 7m<br>7m | landing, batten |
| B22 |  | **Plan review passes cards that misstate a file's contents or conflict with overview decisions and PATTERN files** | [`plan-review-card-vs-overview`](design-plan-review-card-vs-overview.md) |  | 6h<br>5h | loom, stencil, burler |
| B23 |  | **lym gate test: [Explicit] test cannot be selected under a tier filter** | [`gate-explicit-under-tier-filter`](design-gate-explicit-under-tier-filter.md) |  | 6h<br>6h | gate, dotnet |
| B24 |  | **Memory guard over-limit kill line does not say which processes held the memory** | [`memory-guard-kill-no-holders`](design-memory-guard-kill-no-holders.md) |  | 6h<br>6h | gate |
| B25 |  | **A decision record can assign a run a hub-wide config write that its task session is refused** | [`decision-assigns-hubwide-write`](design-decision-assigns-hubwide-write.md) |  | 6h<br>6h | config, loom |
| B26 |  | **Plan fix loop re-defers a carried finding the fixer cannot close** | [`plan-fix-loop-redefers-finding`](design-plan-fix-loop-redefers-finding.md) |  | 6h<br>6h | burler, loom |
| B27 |  | **gate: failure report cuts the findings list at seven lines** | [`gate-report-cuts-findings`](design-gate-report-cuts-findings.md) |  | 6h<br>5h | gate |
| B28 |  | **cold gate fixer: changed behaviour to satisfy a guard with a stale allowlist entry** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) |  | 6h<br>6h | gate |
| B29 |  | **implementer: test baseline taken from new code instead of the old-code run the card asked for** | [`implementer-baseline-new-code`](design-implementer-baseline-new-code.md) |  | 6h<br>6h | webster |
| B30 |  | **fabric remove after fabric checkout leaves the pair's own slug branch and records branches behind** | [`fabric-remove-leaves-branches`](design-fabric-remove-leaves-branches.md) |  | 6h<br>6h | fabric |
| B31 |  | **Retired claude.accounts left every session on the default login** | [`retired-accounts-silent-default`](design-retired-accounts-silent-default.md) |  | 3h<br>17m | claude, config |
| B32 |  | **A before checkout is released before code review, so a measurement that review fixes make stale cannot be redone** | [`before-checkout-freed-early`](design-before-checkout-freed-early.md) |  | 7m<br>7m | webster, burler, stencil |
| B33 |  | **Drift baseline capture child misses 30s start window and outlives the halt** | [`drift-capture-child-outlives`](design-drift-capture-child-outlives.md) |  | 7m<br>7m | drift |
| B34 |  | **heddle renders CLAUDE.md into AGENTS.override.md when the repository has no AGENTS.md** | [`codex-file-copies-claude-md`](design-codex-file-copies-claude-md.md) |  | 6m<br>4m | heddle, codex |
| B35 |  | **Self-check fork's throwaway repository: location is ambiguous and the fork cannot remove it** | [`self-check-repo-location`](design-self-check-repo-location.md) |  | 6m<br>6m | burler, stencil |
| B36 |  | **Fixer's never-git-on-_lym rule is not enforced and leaves no way to size the records branch** | [`fixer-git-on-records-unguarded`](design-fixer-git-on-records-unguarded.md) |  | 6m<br>6m | burler, stencil, process |
| B37 |  | **Code-review fixer cannot take a measurement a finding asks for at the merge base** | [`fixer-no-merge-base-measure`](design-fixer-no-merge-base-measure.md) |  | 6m<br>6m | burler, stencil |
| B38 |  | **Darn-Write stuck after gate attempts never admits lym drift amend** | [`darn-stuck-refuses-drift-amend`](design-darn-stuck-refuses-drift-amend.md) |  | 6m<br>6m | darn, drift |
| B39 |  | **A relaunch record write after two failures drops an ended usage-limit wait** | [`relaunch-record-drops-wait`](design-relaunch-record-drops-wait.md) | T11 | 6m<br>6m | dobby |

### Enhancements (21)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 1d<br>20h | config, landing |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 21h<br>19h | gate, landing |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 2d<br>2d | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 22h<br>22h | config, loom, weaver, webster |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 3d<br>2d | weaver, shed |
| E6 |  | **reedengine tests type tmux answers by hand into fakeTmux** | [`reed-faketmux-stand-in`](design-reed-faketmux-stand-in.md) |  | 6h<br>6h | reed, testkit |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 1d<br>22h | webster |
| E8 |  | **Raddle splits a Sketch into too many tasks** | [`raddle-fewer-larger-parts`](design-raddle-fewer-larger-parts.md) |  | 6h<br>6h | stencil, loom |
| E9 |  | **Review prompt: read a state's writer before a finding narrows when a hook acts on it** | [`review-prompt-read-state-writer`](design-review-prompt-read-state-writer.md) |  | 6h<br>6h | burler, stencil |
| E10 |  | **webster: implementer report cannot express a changed signature** | [`webster-report-changed-signature`](design-webster-report-changed-signature.md) |  | 6h<br>6h | webster |
| E11 |  | **Test-diff size goal unreachable under the plan's own keep list surfaces only in a code fix round** | [`test-size-goal-unreachable`](design-test-size-goal-unreachable.md) |  | 6h<br>7m | burler, stencil |
| E12 |  | **A mid-round parent ruling turns a plan burler fix round into a plan rewrite** | [`ruling-turns-fix-into-rewrite`](design-ruling-turns-fix-into-rewrite.md) |  | 6h<br>6h | burler, loom |
| E13 |  | **Dobby tick: one repository handle per listing, profiled** | [`dobby-tick-one-repo-handle`](design-dobby-tick-one-repo-handle.md) |  | 4h<br>4h | dobby, fabric |
| E14 |  | **Bolt README Settings shows gate slots, farm and the Claude accounts as table rows** | [`readme-settings-accounts-gate`](design-readme-settings-accounts-gate.md) | T24 | 3h<br>3h | board, claude, gate |
| E15 |  | **Pick the Claude account whose quota would go unused first, weighing each reset time** | [`account-pick-by-reset`](design-account-pick-by-reset.md) | T24 | 3h<br>3h | claude, batten |
| E16 |  | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | T11 | 7m<br>7m | claude, gate, testkit |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 7m<br>7m | tools |
| E18 |  | **Landlock area: allow list for per-account Claude config directories** | [`area-claude-account-dirs`](design-area-claude-account-dirs.md) |  | 7m<br>7m | claude, shuttle |
| E19 |  | **Landlock area: per-role rulesets nested in the hub domain** | [`area-per-role-rulesets`](design-area-per-role-rulesets.md) |  | 6m<br>6m | shuttle, reed |
| E20 |  | **Landlock area: refuse a tmux server that runs outside the area's domain** | [`area-refuse-outside-tmux`](design-area-refuse-outside-tmux.md) |  | 6m<br>6m | reed |
| E21 |  | **No board verb lists a project's members, so sessions guess from JSON greps** | [`board-project-members`](design-board-project-members.md) |  | 0m<br>0m | board |

### Features (4)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) | T24 | 6h<br>3h | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) | T24 | 7h<br>3h | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 3d<br>21h | shed, weaver |
| F5 |  | **One verb to check out a colleague's pull request in a pair and open a review agent on it** | [`pr-review-pair-verb`](design-pr-review-pair-verb.md) |  | 6h<br>6h | fabric, shuttle |
