# P0 Root: entries under no project

Rendered 2026-12-03 10:55 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Study: halts per landed run on the current build**<br>• Repeat the 2026-11-27 stop-class count on runs landed since the fixes | [`stop-classes-remeasure`](design-stop-classes-remeasure.md) | darn · docs | landing · Finalize | neve | `A [1]` | 1h<br>20m | batten, arbiter |

## Ready (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Timing report splits review out of the implementer phase**<br>• lym report timing counts review, description and waiting batches as implementer time | [`timing-report-implementer-split`](design-timing-report-implementer-split.md) | darn |  | 2 |  | 1h<br>10m | report |
| T15 | **Cap production file length with a ratchet and split the longest files**<br>• 41 production files pass 1000 lines; a pattern check stops growth and the longest are split | [`production-file-size-cap`](design-production-file-size-cap.md) | darn |  | 3 |  | 1h<br>10m | pattern |
| T17 | **Study: what review rounds and gates caught before landing, and the bugs that escaped** | [`review-catch-count`](design-review-catch-count.md) | darn · docs |  | 4 |  | 5m<br>5m | burler, gate, docs |
| T18 | **Study: one-shot agent against LoomYard on three landed tasks** | [`one-shot-comparison`](design-one-shot-comparison.md) | darn · docs |  | 5 |  | 5m<br>5m | docs |

## Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) | T9 |  | 52m<br>20m | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  |  | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Arbiter circling verbs are refused: no attempt holds the stop**<br>• 4 of 13 arbiter attempts in 40 landed runs had their verb refused and handed the escalation on | [`arbiter-verbs-refused-no-hold`](design-arbiter-verbs-refused-no-hold.md) |  | 8m<br>8m |  |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 3h<br>2h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 2h<br>2h | claude |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 3h<br>3h | claude, shuttle |
