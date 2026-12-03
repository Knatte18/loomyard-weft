# P0 Root: entries under no project

Rendered 2026-12-03 13:37 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Every research report opens with a metadata and outcome preamble** | [`research-report-preamble`](design-research-report-preamble.md) | darn · light | Code-Bouncer | neve | `B [2]` | 2h<br>2h | docs, darn, stencil, pattern, board |
| T2 | **gatecli: broad flow tests in place of narrow ones**<br>• Cut internal/gatecli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-gatecli`](design-broad-tests-gatecli.md) | darn | Darn-Write | neve | `A [1]` | 21m<br>21m | gate, testkit |
| T3 | **README account rows: one line per window, short** | [`readme-account-two-lines`](design-readme-account-two-lines.md) | sampler | Sampler-Session | neve | `B [2]` | 1h<br>1h | board, claude |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli: broad flow tests in place of narrow ones**<br>• Cut internal/loomcli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-loomcli`](design-broad-tests-loomcli.md) | darn |  | 1 |  | 21m<br>21m | loom, testkit |

## Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **reedengine: broad flow tests in place of narrow ones** | [`broad-tests-reedengine`](design-broad-tests-reedengine.md) | darn | T2<br>T4<br>T9 |  |  | 0m<br>0m | testkit, reed |
| T18 | `draft` **reedcli: broad flow tests in place of narrow ones** | [`broad-tests-reedcli`](design-broad-tests-reedcli.md) | darn | T2<br>T4<br>T9 |  |  | 0m<br>0m | testkit, reed |
| T19 | `draft` **fabriccli: broad flow tests in place of narrow ones** | [`broad-tests-fabriccli`](design-broad-tests-fabriccli.md) | darn | T2<br>T4<br>T25 |  |  | 0m<br>0m | testkit, fabric |
| T20 | `draft` **pairteardown: broad flow tests in place of narrow ones** | [`broad-tests-pairteardown`](design-broad-tests-pairteardown.md) | darn | T2<br>T4<br>T7 |  |  | 0m<br>0m | testkit, fabric |
| T21 | `draft` **hubreconcile: broad flow tests in place of narrow ones** | [`broad-tests-hubreconcile`](design-broad-tests-hubreconcile.md) | darn | T2<br>T4 |  |  | 0m<br>0m | testkit, reconcile |
| T22 | `draft` **farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-farmlisten`](design-broad-tests-farmlisten.md) | darn |  |  |  | 0m<br>0m | testkit, farm |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3h<br>3h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 6h<br>5h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 4h<br>4h | claude |
| E8 |  | **Broad flow tests for the packages exempt from the test time budget**<br>• Give the slow packages fabricengine’s cut: narrow tests become a few broad flow tests, rules become tier-0 table rows | [`broad-tests-slow-packages`](design-broad-tests-slow-packages.md) |  |  | 23m<br>21m | testkit, gate, loom, reed, fabric, reconcile, farm |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 6h<br>6h | claude, shuttle |
