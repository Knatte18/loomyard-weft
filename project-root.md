# P0 Root: entries under no project

Rendered 2026-12-03 14:33 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **README account rows: one line per window, short** | [`readme-account-two-lines`](design-readme-account-two-lines.md) | sampler | Sampler-Session | neve | `B [2]` | 2h<br>2h | board, claude |
| T4 | **loomcli: broad flow tests in place of narrow ones**<br>• Cut internal/loomcli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-loomcli`](design-broad-tests-loomcli.md) | darn | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | loom, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **hubreconcile and farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-reconcile-farm`](design-broad-tests-reconcile-farm.md) | darn | T4 |  |  | 56m<br>53m | testkit, reconcile, farm |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 4h<br>3h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>25m | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A window opened with placement next stays on the active desktop** | [`kwin-window-not-placed`](design-kwin-window-not-placed.md) |  | 32m<br>32m | reed, termwindow |
| B2 |  | **farmserve refusal-lift test fails once under load and passes on rerun** | [`farmserve-refusal-lift-flaky`](design-farmserve-refusal-lift-flaky.md) |  | 24m<br>24m | farm, testkit |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 7h<br>6h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 5h<br>5h | claude |
| E5 |  | **Tier0 table tests for the landing batch rules**<br>• The landing batch take, judge and bisect rules are reached only by loomcli tier1 flows | [`landingshed-batch-rule-tests`](design-landingshed-batch-rule-tests.md) |  |  | 20m<br>7m | landing |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 7h<br>7h | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **gatecli: broad flow tests in place of narrow ones**<br>• Cut internal/gatecli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-gatecli`](design-broad-tests-gatecli.md) |  | 1h<br>1h | gate, testkit |
