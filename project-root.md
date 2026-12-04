# P0 Root: entries under no project

Rendered 2026-12-04 08:14 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **A parked entry that lym refuses to release** | [`board-parked-entry`](design-board-parked-entry.md) | darn | Code-Burler-Review | neve | `A [1]` | 26m<br>26m | board, dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Every test passes on the farm as it does locally** | [`farm-only-test-failures`](design-farm-only-test-failures.md) | darn |  | 1 |  | 23m<br>11m | farm, gate, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Machine choice keeps whole Finalize tier2 runs off the farm**<br>• Read the new placement records to find why ChooseMachine picks this machine, then fix it | [`chooser-finalize-local-pick`](design-chooser-finalize-local-pick.md) | darn | T12 |  |  | 35m<br>35m | gate, farm |

## Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Autonomy levels with clear lym-level rules, and triage cadence per beam**<br>• Rename on/full so each says what it allows; one table in lym decides each level; triage immediate or batch per beam | [`autonomy-levels-rules`](design-autonomy-levels-rules.md)<br>[Sketch](decision-autonomy-levels-rules.md) |  | 38m<br>0m | orch, dobby, heddle, board, docs |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 22h<br>21h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>18h | shuttle |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 13h<br>13h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 13h<br>13h | dobby |
