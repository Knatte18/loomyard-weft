# P0 Root: entries under no project

Rendered 2026-12-03 11:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Timing report splits review out of the implementer phase**<br>• lym report timing counts review, description and waiting batches as implementer time | [`timing-report-implementer-split`](design-timing-report-implementer-split.md) | darn | halted · Code-Bouncer | neve | `A [1]` | 2h<br>43m | report |
| T15 | **Cap production file length with a ratchet and split the longest files**<br>• 41 production files pass 1000 lines; a pattern check stops growth and the longest are split | [`production-file-size-cap`](design-production-file-size-cap.md) | darn | landing · Finalize | neve | `A [1]` | 1h<br>43m | pattern |
| T17 | **Study: what review rounds and gates caught before landing, and the bugs that escaped** | [`review-catch-count`](design-review-catch-count.md) | darn · docs | Darn-Write | neve | `A [1]` | 38m<br>38m | burler, gate, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Study: one-shot agent against LoomYard on three landed tasks** | [`one-shot-comparison`](design-one-shot-comparison.md) | darn · docs |  | 1 |  | 38m<br>38m | docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Every research report opens with a metadata and outcome preamble** | [`research-report-preamble`](design-research-report-preamble.md) | darn · light | T17<br>T18<br>T12 |  |  | 7m<br>2m | docs, darn, stencil, pattern, board |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1h<br>53m | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Arbiter circling verbs are refused: no attempt holds the stop**<br>• 4 of 13 arbiter attempts in 40 landed runs had their verb refused and handed the escalation on | [`arbiter-verbs-refused-no-hold`](design-arbiter-verbs-refused-no-hold.md) |  | 41m<br>31m | arbiter, loom |
| B2 |  | **Account show prints a stale blocked-until time** | [`account-blocked-until-stale`](design-account-blocked-until-stale.md) |  | 9m<br>9m | claude |
| B3 |  | **Batten Run-Shed fails while its inner run lives on** | [`batten-shed-spawn-false-fail`](design-batten-shed-spawn-false-fail.md) |  | 0m<br>0m | batten, loom |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 4h<br>3h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 2h<br>2h | claude |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 4h<br>4h | claude, shuttle |
