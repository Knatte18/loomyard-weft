# P0 Root: entries under no project

Rendered 2026-12-04 09:38 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Machine choice keeps whole Finalize tier2 runs off the farm**<br>• Read the new placement records to find why ChooseMachine picks this machine, then fix it | [`chooser-finalize-local-pick`](design-chooser-finalize-local-pick.md) | darn | Darn-Write | neve | `A [1]` | 1h<br>1h | gate, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm dotnet tests fail: test farm cannot install libicu-dev, apt lock denied** | [`farm-test-apt-lock-denied`](design-farm-test-apt-lock-denied.md) | darn | T1 |  |  | 20m<br>20m | farm, gate, dotnet |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Autonomy levels off, halts and full decided by one settlement table, and triage cadence per beam** | [`autonomy-table`](design-autonomy-table.md)<br>[Sketch](decision-autonomy-table.md) | jacquard · solid |  |  |  | 50m<br>50m | orch, dobby, config, reconcile, arbiter, loom, shed, cwd, board, reed, slack, batten, testkit, heddle, docs, pattern |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 23h<br>23h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>19h | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Gate test tier1 farm fixture test burns its 5 minute timeout when farm provisioning fails on apt permission** | [`farm-fixture-test-apt-fail-fast`](design-farm-fixture-test-apt-fail-fast.md) |  | 0m<br>0m | farm, gate, dotnet |
| B2 |  | **Farm: .NET test projects fail to restore (NU1301) from the sent package set** | [`farm-dotnet-test-restore-nu1301`](design-farm-dotnet-test-restore-nu1301.md) |  | 0m<br>0m | farm, dotnet |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 14h<br>14h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 14h<br>14h | dobby |
