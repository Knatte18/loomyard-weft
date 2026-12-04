# P0 Root: entries under no project

Rendered 2026-12-04 11:42 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Autonomy levels off, halts and full decided by one settlement table, and triage cadence per beam** | [`autonomy-table`](design-autonomy-table.md)<br>[Sketch](decision-autonomy-table.md) | jacquard · solid | Weave · Weaver | neve | `A [1]` | 2h<br>2h | orch, dobby, config, reconcile, arbiter, loom, shed, cwd, board, reed, slack, batten, testkit, heddle, docs, pattern |
| T5 | **A run can require a whole tier2 farm run that no run agent is allowed to make** | [`run-agent-whole-tmux-tier-proof`](design-run-agent-whole-tmux-tier-proof.md) | darn | landing · Finalize | neve | `B [2]` | 30m<br>30m | gate, farm, loom, burler |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Test farm servers share one toolchain per test binary** | [`gatecli-farm-shared-toolchain`](design-gatecli-farm-shared-toolchain.md) | darn |  | 1 |  | 1h<br>42m | gate, farm, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Farm gate reports a Go compiler segfault on septim as an ordinary tier1 failure** | [`farm-compiler-crash-as-failure`](design-farm-compiler-crash-as-failure.md) | darn | T5 |  |  | 30m<br>29m | gate, farm |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>1d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>21h | shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  | 17h<br>17h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  | 17h<br>17h | dobby |

## Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Root-mode .NET farm test fails: apt-get install refused the dpkg lock** | [`farm-rootmode-test-apt-lock`](design-farm-rootmode-test-apt-lock.md) |  | 43m<br>43m | farm, gate, dotnet |
| T4 | **Missing-program skips of an upkeep farm pass end when the farm carries the program** | [`upkeep-farm-skip-end`](design-upkeep-farm-skip-end.md) |  | 1h<br>1h | gate, farm |
