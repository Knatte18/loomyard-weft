# P0 Root: entries under no project

Rendered 2026-12-03 19:51 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window _next_ (machine) · Max runs **8** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Full autonomy: the orch releases every buildable note, not only triaged bugs** | [`full-auto-releases-all-notes`](design-full-auto-releases-all-notes.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | docs |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 9h<br>9h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>5h | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests fails on the upkeep gate**<br>• Test wants the run on farm neve but the gate reran it locally after a dotnet-missing skip | [`umask077-farm-test-host-check`](design-umask077-farm-test-host-check.md) |  | 0m<br>0m | farm, gate, dotnet |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 1h<br>1h | board |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 11h<br>11h | claude |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 1h<br>1h | dobby |
