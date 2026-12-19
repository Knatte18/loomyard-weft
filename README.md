# Board

Rendered 2026-12-19 11:25 UTC; every age below is as of then.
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
| Re-login | `A [1]` 11d 8h left, until Dec 30 19:48 UTC; `B [2]` 8d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Approved lym machines run each other's gate tier runs](project-peer-machines.md) (1)

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **lym peer approve always asks for hubs and slots, and shows the pairing code**<br>• An approve with no --hubs or --slots asks for them, or refuses, instead of approving a peer for no hub at a default of 1 or 2 slots; every approve shows the pairing code; add lym version | [`peer-approve-hubs-slots`](design-peer-approve-hubs-slots.md) | darn | Code-Bouncer | neve | `A [1]` | 42m<br>42m | farm |

## [P2 Make the gates fast again](project-gate-speed.md) (9)

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Name the slowest tests in lym gate report** | [`gate-report-slowest-tests`](design-gate-report-slowest-tests.md) | darn | Drift-Baseline | neve |  | 1h<br>1m | gate |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Rewrite internal/loomcli tests as broad flow tests** | [`loomcli-broad-flow-tests`](design-loomcli-broad-flow-tests.md) | darn |  | 1 |  | 0m<br>0m | testkit |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | T14 |  |  | 14h<br>14h | dobby, batten |
| T9 | **Cut internal/gatecli test time to the 60 s package budget** | [`gatecli-test-cost-cut`](design-gatecli-test-cost-cut.md) | darn | T3 |  |  | 1h<br>1m | gate, testkit |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Run internal/farmlive at release, not in every gate** | [`farmlive-release-only`](design-farmlive-release-only.md) | darn | T9 |  |  | 1h<br>1m | gate, farm, deploy |

### Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Rewrite internal/battencli tests as broad flow tests** | [`battencli-broad-flow-tests`](design-battencli-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |
| T16 | `draft` **Rewrite internal/boardengine tests as broad flow tests** | [`boardengine-broad-flow-tests`](design-boardengine-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |
| T17 | `draft` **Rewrite internal/fabriccli tests as broad flow tests** | [`fabriccli-broad-flow-tests`](design-fabriccli-broad-flow-tests.md) | darn |  |  |  | 0m<br>0m | testkit |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>16h | dobby, batten |

## [P3 Neve and Septim run full auto overnight with no one watching](project-unattended-nights.md) (0)

`unattended-nights` · Age 2d · Lane `fast` · Owner `neve`

A paired Septim takes lym updates from Neve over the peer link and recovers from a bad one, and the autonomy module settles every stop a night brings

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 3w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Tented sessions overrun the 16384 session_bytes budget** | [`tent-session-bytes-overrun`](design-tent-session-bytes-overrun.md) | darn · solid | landing · Finalize | neve | `A [1]` | 14h<br>14h | shuttle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0** | [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)<br>[Sketch](decision-tent-policy-agent-cache.md) | arras · solid | T5<br>T10 |  |  | 15h<br>1m | shuttle, cwd, gate, codex, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Name the program, run and hub of a tenter budget alert, and send it only to that hub orch**<br>• Needs a tenter release whose events carry a label the caller sets per start | [`tenter-start-label-attribution`](design-tenter-start-label-attribution.md) |  | 21m<br>21m |  |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tenter session_bytes notice names no program, run or hub, and repeats every few seconds** | [`tenter-bytes-notice-names-no-run`](design-tenter-bytes-notice-names-no-run.md) | darn · solid | landing · Finalize | neve | `A [1]` | 13h<br>29m | shuttle, creel |
| T12 | **Bound how long a replaced binary holds every pass**<br>• Once a replaced lym binary is seen, no pass starts until every pass in flight ends | [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md) | darn | landing · Finalize | neve | `A [1]` | 15h<br>34m | dobby |
| T14 | **Contain a panic in a goroutine an in-process pass starts**<br>• A panic in a goroutine a pass starts ends the dobby; a recovered pass panic leaves its file locks held | [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 15h<br>15h | dobby, batten |
| T15 | **Pusher writes .lym at the worktree root: the anchor falls back to root before its record exists**<br>• A location resolved before .lym-anchor is written falls back to the worktree root, so the pusher can write .lym there and block Preflight | [`anchor-root-fallback`](design-anchor-root-fallback.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 1h<br>28m | cwd, fabric |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Carry an in-process pass's gate to its board sync, records push, owner pull and registration**<br>• A pause still lets a few network calls of a pass the dobby runs in process go out unheld and unmarked | [`dobby-pass-gate-remaining-calls`](design-dobby-pass-gate-remaining-calls.md) | darn · solid | T14<br>T1 |  |  | 1h<br>1h | dobby, tender, batten, board, landing |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile** | [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md) | darn · solid | T14<br>T1<br>T2 |  |  | 1h<br>1h | dobby, batten, landing |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure a cold restore's sent bytes in each sandbox hub**<br>• Measure a cold restore's sent bytes against session_bytes in each sandbox hub under mode: log | [`cold-restore-sent-bytes`](design-cold-restore-sent-bytes.md) | darn | T6 |  |  | 15h<br>34m | shuttle |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 13d<br>4d | codex, shuttle |
| E4 |  | **Measure the re-exec hold over a day and retune its bound** | [`dobby-reexec-hol-followup-ef7bb3`](design-dobby-reexec-hol-followup-ef7bb3.md) |  | 12m<br>12m | dobby |
