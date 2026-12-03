# P0 Root: entries under no project

Rendered 2026-12-03 15:28 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A window opened with placement next stays on the active desktop** | [`kwin-window-not-placed`](design-kwin-window-not-placed.md) | darn | Darn-Write | neve | `A [1]` | 1h<br>46m | reed, termwindow |
| T2 | **Board README publishes the farm address and account usage**<br>• The rendered board README in a public Bolt repo shows the farm listen address and per-machine details | [`readme-public-machine-details`](design-readme-public-machine-details.md) | darn | Code-Burler-Review | neve | `A [1]` | 29m<br>15m | board, farm |
| T17 | **hubreconcile and farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-reconcile-farm`](design-broad-tests-reconcile-farm.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | testkit, reconcile, farm |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Hub event record pushes local config values to Bolt**<br>• Config events copy machine and local layer values into the pushed Bolt record | [`event-record-local-config-values`](design-event-record-local-config-values.md) | darn |  | 1 |  | 29m<br>15m | config, report |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 5h<br>4h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1h | shuttle |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Digest keeps a merged note apart from the task it joined**<br>• lym report digest shows a note folded in by board merge as its own group | [`digest-merge-joins-groups`](design-digest-merge-joins-groups.md) |  | 14m<br>14m | report |
| B2 |  | **farmserve refusal-lift test fails once under load and passes on rerun** | [`farmserve-refusal-lift-flaky`](design-farmserve-refusal-lift-flaky.md) |  | 1h<br>1h | farm, testkit |
| B3 |  | **Digest shows reused handles for gone entries**<br>• lym report digest heads a removed entry by a handle another entry now holds | [`digest-stale-handles`](design-digest-stale-handles.md) |  | 14m<br>14m | report |

## Enhancements (5)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 8h<br>7h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 6h<br>6h | claude |
| E5 |  | **Tier0 table tests for the landing batch take and bisect rules**<br>• The landing batch take and bisect rules have no tier0 table tests; the judge rule is built | [`landingshed-batch-rule-tests`](design-landingshed-batch-rule-tests.md) |  |  | 1h<br>30m | landing |
| E6 |  | **Settable waits in the farm subprocesses for gatecli tests**<br>• gatecli farm flow tests sit out real waits in the farm subprocesses that no test seam reaches | [`gatecli-farm-flow-waits`](design-gatecli-farm-flow-waits.md) |  |  | 15m<br>15m | gate, farm |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 8h<br>8h | claude, shuttle |
