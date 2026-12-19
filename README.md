# Board

Rendered 2026-12-19 20:52 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **14** | **A** | **auto** | `14` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 10d 22h left, until Dec 30 19:48 UTC; `B [2]` 8d 12h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 4d · Owner `neve`

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (1)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T12<br>T15 |  |  | 7h<br>6h | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (29)

[`test-cut`](design-test-cut.md) · Age 6h · Owner `neve`

### Running (11)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fold hubreconcile tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hubreconcile processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hubreconcile`](design-test-fold-hubreconcile.md) | darn | Code-Burler-Review | neve | `B [2]` | 26m<br>26m | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md)<br>[Sketch](decision-test-cut-webster.md) | tapestry · light | Code-Burler-Fix | neve | `B [2]` | 6h<br>6h | testkit |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md)<br>[Sketch](decision-test-cut-gate-report.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>5h | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md)<br>[Sketch](decision-test-cut-reed.md) | tapestry · light | halted · Code-Bouncer | neve | `A [1]` | 6h<br>6h | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md)<br>[Sketch](decision-test-cut-dobby-batten.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |
| T13 | **Fold ideengine narrow tests into a few broad flows that build hubs once**<br>• Pilot of the second test-cut wave: cut ideengine processes and git setups by folding per-subtest hub builds into a few broad flows<br>• `beam: land_notice on` | [`test-fold-ideengine`](design-test-fold-ideengine.md) | darn | landing · Finalize | neve | `A [1]` | 54m<br>48m | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md)<br>[Sketch](decision-test-cut-board-creel-slack.md) | tapestry · light | Code-Burler-Fix | neve | `A [1]` | 6h<br>6h | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md)<br>[Sketch](decision-test-cut-shed.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>5h | testkit |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md)<br>[Sketch](decision-test-cut-loom-plan.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md)<br>[Sketch](decision-test-cut-cli-misc.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 6h<br>6h | testkit |

### Ready (16)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fold machinecli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/machinecli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-machinecli`](design-test-fold-machinecli.md) | darn |  | 1 |  | 26m<br>26m | testkit |
| T22 | **Fold cleanupcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/cleanupcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-cleanupcli`](design-test-fold-cleanupcli.md) | darn |  | 2 |  | 26m<br>26m | testkit |
| T23 | **Fold adoptcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/adoptcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-adoptcli`](design-test-fold-adoptcli.md) | darn |  | 3 |  | 26m<br>26m | testkit |
| T24 | **Fold hubgeom tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hubgeom processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hubgeom`](design-test-fold-hubgeom.md) | darn |  | 4 |  | 26m<br>26m | testkit |
| T25 | **Fold viewcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/viewcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-viewcli`](design-test-fold-viewcli.md) | darn |  | 5 |  | 26m<br>26m | testkit |
| T26 | **Fold tendercli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/tendercli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-tendercli`](design-test-fold-tendercli.md) | darn |  | 6 |  | 26m<br>26m | testkit |
| T27 | **Fold heddleengine tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/heddleengine processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-heddleengine`](design-test-fold-heddleengine.md) | darn |  | 7 |  | 26m<br>26m | testkit |
| T28 | **Fold hardencli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/hardencli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-hardencli`](design-test-fold-hardencli.md) | darn |  | 8 |  | 26m<br>26m | testkit |
| T29 | **Fold runpusher tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/runpusher processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-runpusher`](design-test-fold-runpusher.md) | darn |  | 9 |  | 26m<br>26m | testkit |
| T30 | **Fold shedcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/shedcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-shedcli`](design-test-fold-shedcli.md) | darn |  | 10 |  | 26m<br>26m | testkit |
| T31 | **Fold preflight tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/preflight processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-preflight`](design-test-fold-preflight.md) | darn |  | 11 |  | 26m<br>26m | testkit |
| T32 | **Fold forkaudit tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut tools/forkaudit processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-forkaudit`](design-test-fold-forkaudit.md) | darn |  | 12 |  | 25m<br>25m | testkit |
| T33 | **Fold tenting tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/tenting processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-tenting`](design-test-fold-tenting.md) | darn |  | 13 |  | 25m<br>25m | testkit |
| T35 | **Fold heddlecli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/heddlecli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-heddlecli`](design-test-fold-heddlecli.md) | darn |  | 14 |  | 25m<br>25m | testkit |
| T36 | **Fold preflightshed tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/preflightshed processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-preflightshed`](design-test-fold-preflightshed.md) | darn |  | 15 |  | 25m<br>25m | testkit |
| T37 | **Fold configcli tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/configcli processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-configcli`](design-test-fold-configcli.md) | darn |  | 16 |  | 25m<br>25m | testkit |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **driftcli integration tests repeat the engine capture and compare cases**<br>• internal/driftcli integration tests repeat capture and compare cases that internal/driftengine flows now hold | [`driftcli-repeats-engine-cases`](design-driftcli-repeats-engine-cases.md) | darn · light | T19 |  |  | 3h<br>3h | drift |
| T34 | **Fold verifytree tests into a few broad flows that build fixtures once**<br>• Second test-cut wave: cut internal/verifytree processes and git setups by folding per-test fixture builds into a few flows<br>• `beam: land_notice off` | [`test-fold-verifytree`](design-test-fold-verifytree.md) | darn | T6 |  |  | 25m<br>25m | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) |  | 9h<br>2h |  |

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A landing notice waits for the batched dobby report instead of reaching the orch at once**<br>• testtiming-redundancy-memory landed at 19:06 on 2026-12-19; its notice reached the orch only in a batched dobby report about 40 minutes later | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | Darn-Write | neve | `A [1]` | 2h<br>24m | dobby, creel |
| T6 | **Cost gate halts a run on baselines set by landings the branch lacks** | [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md) | darn · solid | Darn-Write | neve | `A [1]` | 2h<br>24m | gate, loom |
| T20 | **Measure a cold restore sent bytes per language from lym, with no operator step**<br>• Build a measurement of a cold restore sent bytes inside a tent of its own, run it per language and propose session_bytes | [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 3h<br>53m | shuttle, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 6h<br>2h | gate, farm |
| T38 | **Size the farm RAM root from the machine memory instead of a fixed 16 GB**<br>• The 16 GB RAM root caps the farm while septim has 64 GB; size it from memory with a per-machine override<br>• `beam: land_notice on` | [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md) | darn | T19 |  |  | 6m<br>6m | farm |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Farm gate calls are refused while a landing's release is on its way to the farm** | [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md) | darn · solid | T10<br>T21 |  |  | 36m<br>35m | gate, farm, deploy |
| T3 | **Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live**<br>• Profile and cut the 150-220 MiB the long-lived lym processes still hold after the loop fold | [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md) | darn | T12<br>T10<br>T17<br>T29<br>T2<br>T21<br>T6 |  |  | 33m<br>13m | loom, dobby, gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **A beam's merge-in task reports an older merge commit as its landing and leaves the beam without the parent** | [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md) | darn · solid | T5<br>T2<br>T3 |  |  | 1m<br>0m | landing, dobby |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | `draft` **Preflight worktree-clean blocks a run on lym's own untracked .lym/ directory** | [`preflight-untracked-dot-lym`](design-preflight-untracked-dot-lym.md) | darn · light |  |  |  | 1m<br>0m | preflight, fabric |
| T41 | `draft` **lym gate test --tier 3 hides passing tests' output rows and refuses targets without a hint** | [`gate-test-output-hint`](design-gate-test-output-hint.md) | darn · light | T21<br>T6<br>T20<br>T1<br>T3 |  |  | 1m<br>0m | gate, dotnet |

### Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: let WSL use 48 GB** | [`septim-wsl-memory-48gb`](design-septim-wsl-memory-48gb.md) |  | 6m<br>6m |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the dobby CPU and pusher starts after in-process passes** | [`dobby-pass-wave-c21aa2-decisions`](design-dobby-pass-wave-c21aa2-decisions.md) |  | 7m<br>7m |  |
