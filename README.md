# Board

Rendered 2026-12-19 10:16 UTC; every age below is as of then.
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
| Re-login | `A [1]` 11d 9h left, until Dec 30 19:48 UTC; `B [2]` 8d 23h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (2)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Live trial of peer machines: Neve sends a gate run to Septim under WSL2**<br>• Prove the OS pieces the fakes stand in for, on two real machines at home | [`peer-machines-live-trial`](design-peer-machines-live-trial.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>28m | farm, gate |
| T17 | **Farm start probe asks a native Linux machine for WSL settings**<br>• farmserve.ProbeMachine runs the swap and interop probes with WSL ways forward on every machine, so lym peer start on native Linux fails its own-user farm server | [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md) | darn | Darn-Write | neve | `A [1]` | 5m<br>5m | farm |

## [P2 Make the gates fast again](project-gate-speed.md) (7)

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Count which git commands lym and its tests run, and which can batch** | [`git-call-census`](design-git-call-census.md) | darn | Describe | neve | `B [2]` | 35m<br>35m | gate, git |
| T16 | **Cut the sleeps in internal/farmlive's tests** | [`farmlive-test-sleep`](design-farmlive-test-sleep.md) | darn | landing · Finalize | neve | `A [1]` | 44m<br>44m | gate, testkit |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | T14 |  |  | 13h<br>13h | dobby, batten |
| T3 | **Name the slowest tests in lym gate report** | [`gate-report-slowest-tests`](design-gate-report-slowest-tests.md) | darn | T6 |  |  | 29m<br>29m | gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Cut internal/gatecli test time to the 60 s package budget** | [`gatecli-test-cost-cut`](design-gatecli-test-cost-cut.md) | darn | T6<br>T3 |  |  | 29m<br>29m | gate, testkit |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | T16<br>T3<br>T9<br>T6 |  |  | 24m<br>24m | gate, farm, deploy |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>15h | dobby, batten |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (0)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Rerun tenter trial step 3 on cs once a tent lets the .NET test host bind**<br>• cs is red at the tented tests; sbone and lyt are green with tenting left on | [`trial-step3-rer-c9a015-decisions`](design-trial-step3-rer-c9a015-decisions.md) | darn | landing · Finalize | neve | `A [1]` | 12h<br>35m | shuttle |
| T5 | **Tented sessions overrun the 16384 session_bytes budget** | [`tent-session-bytes-overrun`](design-tent-session-bytes-overrun.md) | darn · solid | Darn-Write | neve | `A [1]` | 13h<br>12h | shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | T5 |  |  | 14h<br>1h | shuttle, cwd, gate, codex, docs |

## [P0 Root: entries under no project](project-root.md) (15)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Refuse a run a helper script in another language than its repository's** | [`run-scripts-in-repo-language`](design-run-scripts-in-repo-language.md) | darn | Code-Burler-Fix | neve | `A [1]` | 56m<br>56m | loom, stencil |
| T13 | **Hold an in-process pass's network calls under a pause**<br>• No pause holds or marks the git and GitHub calls of a pass the dobby runs in its own process | [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 14h<br>14h | dobby, tender |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | T13 |  |  | 14h<br>14h | dobby, batten |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tenter session_bytes notice names no program, run or hub, and repeats every few seconds** | [`tenter-bytes-notice-names-no-run`](design-tenter-bytes-notice-names-no-run.md) | darn · solid | T6<br>T5 |  |  | 12h<br>12h | shuttle, creel |
| T15 | **Pusher writes .lym at the worktree root: the anchor falls back to root before its record exists**<br>• A location resolved before .lym-anchor is written falls back to the worktree root, so the pusher can write .lym there and block Preflight | [`anchor-root-fallback`](design-anchor-root-fallback.md) | darn · solid | T6 |  |  | 29m<br>28m | cwd, fabric |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Carry an in-process pass's gate to its board sync, records push, owner pull and registration**<br>• A pause still lets a few network calls of a pass the dobby runs in process go out unheld and unmarked | [`dobby-pass-gate-remaining-calls`](design-dobby-pass-gate-remaining-calls.md) | darn · solid | T13<br>T14<br>T1 |  |  | 37m<br>36m | dobby, tender, batten, board, landing |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T13<br>T14<br>T1<br>T2 |  |  | 4m<br>3m | dobby, batten, landing |

### Operator steps (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Operator step for peer-machines-live-trial, asked in question #9829** | [`step-peer-machines-live-e65dc38c`](design-step-peer-machines-live-e65dc38c.md) |  | 24m<br>24m |  |
| U3 |  | **Operator step for peer-machines-live-trial, asked in question #9844** | [`step-peer-machines-live-77bf6d4b`](design-step-peer-machines-live-77bf6d4b.md) |  | 1m<br>1m |  |
| U4 |  | **Operator step for peer-machines-live-trial, asked in question #9852** | [`step-peer-machines-live-862009c9`](design-step-peer-machines-live-862009c9.md) |  | 0m<br>0m |  |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R3 |  | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | T6 |  | 14h<br>14h | shuttle |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 12d<br>4d | codex, shuttle |
| E2 |  | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) |  | 14h<br>14h | dobby |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Keep one board entry per recurring friction, with a count of the runs it stopped**<br>• Fold a repeat stop into its open entry by lym code and count it, so recurring friction shows on the board | [`recurring-friction-one-entry`](design-recurring-friction-one-entry.md) |  | 17h<br>17h | board, selfreport, dobby |
| F2 |  | **Decide on the findings of the whole-tree tier timing study**<br>• lym gate report cannot list per-run tier times, so tier 2 and the before comparison are unanswered | [`bench-tier-time-b4678b-decisions`](design-bench-tier-time-b4678b-decisions.md) |  | 54m<br>54m |  |
