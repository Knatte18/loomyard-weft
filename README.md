# Board

Rendered 2026-12-19 14:26 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 11d 5h left, until Dec 30 19:48 UTC; `B [2]` 8d 19h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

## [P2 Make the gates fast again](project-gate-speed.md) (7)

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Serve the production git reads of the fabric engine and loomcli through the in-process go-git reader** | [`git-reads-in-process`](design-git-reads-in-process.md) | darn | Code-Burler-Fix | neve | `A [1]` | 40m<br>40m | git, gate, testkit |
| T4 | **Cut the git processes of loomcli, pairteardown and beamcli in production code and tests** | [`loomcli-pair-beam-git-cut`](design-loomcli-pair-beam-git-cut.md) | darn | landing · Finalize | neve | `A [1]` | 40m<br>40m | git, gate, testkit |
| T7 | **Judge a branch that predates a baseline cut against its own base, or merge the parent first** | [`baseline-stale-branch`](design-baseline-stale-branch.md) | darn | halted · Code-Bouncer | neve | `B [2]` | 31m<br>31m | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Share git reads across one landing Finalize in landingshed and the fabric engine** | [`finalize-read-sharing`](design-finalize-read-sharing.md) | darn | T3 |  |  | 21m<br>20m | git, gate, landing |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the git processes of a pair add in the fabric engine and the hub builder** | [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md) | darn | T3<br>T2 |  |  | 20m<br>20m | git, gate, testkit |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T18<br>T6<br>T12<br>T15 |  |  | 1h<br>3m | dobby, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>19h | dobby, batten |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (0)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (11)

[`test-cut`](design-test-cut.md) · Age 14m · Owner `neve`

### Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Replace the shuttle engine's narrow tests with broad flows** | [`test-cut-shuttle`](design-test-cut-shuttle.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 14m<br>6m | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 6m<br>6m | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 5m<br>5m | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 5m<br>3m | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md) | tapestry · light | Discussion-Write | neve | `A [1]` | 5m<br>5m | testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md) | tapestry · light |  | 1 |  | 5m<br>3m | testkit |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md) | tapestry · light | T4 |  |  | 5m<br>4m | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md) | tapestry · light | T4 |  |  | 4m<br>4m | testkit |
| T20 | **Keep test suites from regrowing: fix rows over new tests, and a test count baseline** | [`test-growth-guard`](design-test-growth-guard.md) | darn · light | T7 |  |  | 0m<br>0m | gate, testkit, pattern, heddle, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md) | tapestry · light | T7<br>T20 |  |  | 6m<br>0m | testkit |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md) | tapestry · light | T8<br>T18 |  |  | 5m<br>5m | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | Plan-Burler-Review | neve | `B [2]` | 18h<br>3h | shuttle, cwd, gate, codex, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) |  | 3h<br>3h |  |

## [P0 Root: entries under no project](project-root.md) (3)

Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | darn | T6 |  |  | 18h<br>3h | shuttle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T3<br>T4<br>T8 |  |  | 4h<br>20m | dobby, batten, landing |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
