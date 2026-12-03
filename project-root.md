# P0 Root: entries under no project

Rendered 2026-12-03 18:36 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window _next_ (machine) · Max runs **12** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) | darn | landing · Finalize | neve | `A [1]` | 11h<br>44m | claude, shuttle |
| T17 | **Full autonomy: the orch releases every buildable note, not only triaged bugs** | [`full-auto-releases-all-notes`](design-full-auto-releases-all-notes.md) | darn · light | Darn-Write | neve | `A [1]` | 12m<br>12m | docs |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 8h<br>8h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>4h | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A plain worktree tier run can be placed on the farm** | [`farmbar-plain-worktree`](design-farmbar-plain-worktree.md) |  | 4m<br>0m | gate, farm |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 11h<br>0m | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 9h<br>9h | claude |
