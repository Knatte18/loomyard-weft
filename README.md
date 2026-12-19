# Board

Rendered 2026-12-19 15:05 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **12** | **A** | **auto** | `12` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 11d 4h left, until Dec 30 19:48 UTC; `B [2]` 8d 18h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (0)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

## [P2 Make the gates fast again](project-gate-speed.md) (4)

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Serve the production git reads of the fabric engine and loomcli through the in-process go-git reader** | [`git-reads-in-process`](design-git-reads-in-process.md) | darn | landing · Finalize | neve | `A [1]` | 1h<br>1h | git, gate, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Share git reads across one landing Finalize in landingshed and the fabric engine** | [`finalize-read-sharing`](design-finalize-read-sharing.md) | darn | T3 |  |  | 1h<br>1h | git, gate, landing |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the git processes of a pair add in the fabric engine and the hub builder** | [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md) | darn | T3<br>T2 |  |  | 1h<br>1h | git, gate, testkit |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | `draft` **Cut fixture-setup and transport git in the fabricengine test rig** | [`git-reads-in-pro-followup-da5076`](design-git-reads-in-pro-followup-da5076.md) | darn · solid |  |  |  | 2m<br>2m | fabric, git, gate, testkit |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (4)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Send gate runs to the farm through listener restarts and redeploys, and tier0 farm-first** | [`farm-keep-runs-on-septim`](design-farm-keep-runs-on-septim.md) | darn · light | T20 |  |  | 29m<br>19m | gate, farm |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T3<br>T8 |  |  | 4h<br>19m | dobby, batten, landing |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T18<br>T6<br>T12<br>T15 |  |  | 2h<br>19m | dobby, batten |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>19m | dobby, batten |

## [P4 Replace narrow tests with broad flows across the codebase, as in the fabric engine](project-test-cut.md) (11)

[`test-cut`](design-test-cut.md) · Age 54m · Owner `neve`

### Running (9)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Replace the shuttle engine's narrow tests with broad flows** | [`test-cut-shuttle`](design-test-cut-shuttle.md)<br>[Sketch](decision-test-cut-shuttle.md) | tapestry · light | Plan-Write | neve | `B [2]` | 53m<br>45m | testkit |
| T9 | **Replace webster's narrow tests with broad flows** | [`test-cut-webster`](design-test-cut-webster.md) | tapestry · light | Discussion-Burler-Fix | neve | `A [1]` | 45m<br>45m | testkit |
| T11 | **Replace reed's narrow tests with broad flows** | [`test-cut-reed`](design-test-cut-reed.md)<br>[Sketch](decision-test-cut-reed.md) | tapestry · light | Discussion-Bouncer | neve | `A [1]` | 45m<br>45m | testkit |
| T12 | **Replace the dobby's and batten's narrow tests with broad flows** | [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md)<br>[Sketch](decision-test-cut-dobby-batten.md) | tapestry · light | Plan-Write | neve | `B [2]` | 45m<br>43m | testkit |
| T14 | **Replace board, creel and Slack narrow tests with broad flows** | [`test-cut-board-creel-slack`](design-test-cut-board-creel-slack.md)<br>[Sketch](decision-test-cut-board-creel-slack.md) | tapestry · light | Discussion-Bouncer | neve | `A [1]` | 44m<br>44m | testkit |
| T15 | **Replace the shed packages' narrow tests with broad flows** | [`test-cut-shed`](design-test-cut-shed.md)<br>[Sketch](decision-test-cut-shed.md) | tapestry · light | Plan-Write | neve | `A [1]` | 44m<br>42m | testkit |
| T17 | **Replace loom and plan narrow tests with broad flows** | [`test-cut-loom-plan`](design-test-cut-loom-plan.md) | tapestry · light | Discussion-Burler-Review | neve | `B [2]` | 44m<br>44m | testkit |
| T19 | **Replace cmd/lym, drift, farmserve, orch and beam narrow tests with broad flows** | [`test-cut-cli-misc`](design-test-cut-cli-misc.md) | tapestry · light | Discussion-Bouncer | neve | `A [1]` | 44m<br>44m | testkit |
| T20 | **Keep test suites from regrowing: fix rows over new tests, and a test count baseline** | [`test-growth-guard`](design-test-growth-guard.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 40m<br>40m | gate, testkit, pattern, heddle, docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Replace gatecli's and the report engine's narrow tests with broad flows** | [`test-cut-gate-report`](design-test-cut-gate-report.md) | tapestry · light | T20 |  |  | 45m<br>6m | testkit |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Replace landing, fabric and git layer narrow tests with broad flows** | [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md) | tapestry · light | T8<br>T18 |  |  | 44m<br>6m | testkit |

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | Weave · Weaver | neve | `A [1]` | 19h<br>3h | shuttle, cwd, gate, codex, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) |  | 4h<br>4h |  |

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Change an approved peer's slot cap with lym peer slots**<br>• A slot-only verb for an approved peer, with --yes outside any strand so the Septim admin link can run it | [`peer-slots-verb`](design-peer-slots-verb.md) | darn | Code-Burler-Fix | neve | `B [2]` | 20m<br>20m | farm, cli |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | darn | T6 |  |  | 19h<br>4h | shuttle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **lym gate test -update on the farm reports a pass and drops the written files** | [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md) | darn · light | T6<br>T3<br>T2<br>T8<br>T20<br>T4<br>T7<br>T10 |  |  | 16m<br>15m | gate, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
