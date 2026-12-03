# P0 Root: entries under no project

Rendered 2026-12-03 13:15 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Every research report opens with a metadata and outcome preamble** | [`research-report-preamble`](design-research-report-preamble.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | docs, darn, stencil, pattern, board |
| T2 | **gatecli: broad flow tests in place of narrow ones**<br>• Cut internal/gatecli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-gatecli`](design-broad-tests-gatecli.md) | darn | starting · Worktree-Create | neve |  | 0m<br>0m | gate, testkit |
| T3 | **README account rows: one line per window, short** | [`readme-account-two-lines`](design-readme-account-two-lines.md) | sampler | Sampler-Session | neve | `B [2]` | 55m<br>55m | board, claude |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli: broad flow tests in place of narrow ones**<br>• Cut internal/loomcli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-loomcli`](design-broad-tests-loomcli.md) | darn |  | 1 |  | 0m<br>0m | loom, testkit |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3h<br>2h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) |  | 1h<br>1h | dobby, fabric |
| B2 |  | **Batten notice hold misses an arbiter still starting** | [`batten-notice-strandless-arbiter`](design-batten-notice-strandless-arbiter.md) |  | 1h<br>1h | batten, arbiter |
| B3 |  | **Gate tier 3 runs on this machine, never on the farm**<br>• Hand-run tier 3 tests need the local desktop session; the farm lacks it | [`gate-tier3-runs-local`](design-gate-tier3-runs-local.md) |  | 11m<br>11m | gate, farm |
| B4 |  | **Pair removal mistakes a colleague branch ending in the slug for the pair own**<br>• inspectPair should tell a colleague branch knut/<slug> from the pair warp branch | [`fabric-colleague-branch-slug`](design-fabric-colleague-branch-slug.md) |  | 9m<br>9m | fabric |

## Enhancements (7)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 6h<br>4h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 4h<br>4h | claude |
| E5 |  | **Under full autonomy the orch triages and releases bug fixes itself** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) |  |  | 1h<br>1h | orch, dobby, board |
| E6 |  | **Reed status line button that sets the autonomy level** | [`reed-autonomy-button`](design-reed-autonomy-button.md) |  |  | 1h<br>1h | reed, config |
| E7 |  | **lym stops typing /color into the sessions it starts** | [`drop-session-color`](design-drop-session-color.md) |  |  | 35m<br>35m | shuttle, orch |
| E8 |  | **Broad flow tests for the packages exempt from the test time budget**<br>• Give the slow packages fabricengine’s cut: narrow tests become a few broad flow tests, rules become tier-0 table rows | [`broad-tests-slow-packages`](design-broad-tests-slow-packages.md) |  |  | 2m<br>0m | testkit, gate, loom, reed, fabric, reconcile, farm |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 5h<br>5h | claude, shuttle |
