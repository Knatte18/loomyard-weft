# Board

Rendered 2026-12-19 19:58 UTC; every age below is as of then.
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
| Re-login | `A [1]` 10d 23h left, until Dec 30 19:48 UTC; `B [2]` 8d 13h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 4d · Owner `neve`

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (2)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) | darn · research | Darn-Write | neve | `B [2]` | 1d<br>10m | dobby, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T12<br>T15 |  |  | 6h<br>5h | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (12)

[`test-cut`](design-test-cut.md) · Age 5h · Owner `neve`

### Running (10)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Replace the shuttle engine's narrow tests with broad flows** | [`test-cut-shuttle`](design-test-cut-shuttle.md)<br>[Sketch](decision-test-cut-shuttle.md) | tapestry · light | landing · Finalize | neve | `B [2]` | 5h<br>5h | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md)<br>[Sketch](decision-test-cut-webster.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md)<br>[Sketch](decision-test-cut-gate-report.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 5h<br>4h | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md)<br>[Sketch](decision-test-cut-reed.md) | tapestry · light | Weave · Weaver | neve | `A [1]` | 5h<br>5h | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md)<br>[Sketch](decision-test-cut-dobby-batten.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md)<br>[Sketch](decision-test-cut-board-creel-slack.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md)<br>[Sketch](decision-test-cut-shed.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)<br>[Sketch](decision-test-cut-landing-fabric.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>4h | testkit |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md)<br>[Sketch](decision-test-cut-loom-plan.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md)<br>[Sketch](decision-test-cut-cli-misc.md) | tapestry · light | Weave · Weaver | neve | `B [2]` | 5h<br>5h | testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **driftcli integration tests repeat the engine capture and compare cases**<br>• internal/driftcli integration tests repeat capture and compare cases that internal/driftengine flows now hold | [`driftcli-repeats-engine-cases`](design-driftcli-repeats-engine-cases.md) | darn · light | T19 |  |  | 2h<br>2h | drift |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | `draft` **Fold ideengine narrow tests into a few broad flows that build hubs once**<br>• Pilot of the second test-cut wave: cut ideengine processes and git setups by folding per-subtest hub builds into a few broad flows<br>• `beam: land_notice on` | [`test-fold-ideengine`](design-test-fold-ideengine.md) | tapestry · light |  |  |  | 0m<br>0m | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) |  | 8h<br>1h |  |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **An account keeps a stale five-hour reading after its plan dropped the window**<br>• lym claude account show still lists a five-hour reading for B from 2026-12-10, marked stale, though B plan has no five-hour window now | [`stale-five-hour-window-shown`](design-stale-five-hour-window-shown.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 15m<br>15m | shuttle, claude |
| T7 | **Fold lym wait-only processes and heap-profile each long-lived kind**<br>• Fold the processes that only wait for another into the ones they wait on, load only what each verb needs, and measure every long-lived kind before and after | [`lym-wait-process-fold`](design-lym-wait-process-fold.md) | darn | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | loom, shed, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Measure the grown heap of waiting loom step, dobby and pusher once installed**<br>• Live after figures of the processes whose heap grows while they wait | [`wait-process-live-after-figures`](design-wait-process-live-after-figures.md) | darn · research | T7 |  |  | 35m<br>34m | loom, shed, gate |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T10 |  |  | 5h<br>1h | gate, farm |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A landing notice waits for the batched dobby report instead of reaching the orch at once**<br>• testtiming-redundancy-memory landed at 19:06 on 2026-12-19; its notice reached the orch only in a batched dobby report about 40 minutes later | [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md) | darn · light | T5 |  |  | 1h<br>11m | dobby, creel |
| T6 | **Cost gate halts a run on baselines set by landings the branch lacks** | [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md) | darn · solid | T21 |  |  | 1h<br>1h | gate, loom |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Steps to measure first-restore sent bytes per sandbox hub against session_bytes | [`cold-restore-measure`](design-cold-restore-measure.md) |  | 3h<br>3h | shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decisions from the Go test package cost ranking**<br>• Pilot internal/ideengine; decide on hubforge and the non-git heavy packages | [`test-cut-rank-by-cost-decisions`](design-test-cut-rank-by-cost-decisions.md) |  | 7m<br>7m |  |
