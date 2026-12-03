# P0 Root: entries under no project

Rendered 2026-12-03 08:00 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A network-tier test runs the PR-review verb against real GitHub when its code changes**<br>• Finalize runs a real-GitHub end-to-end test of the PR-review verb only when a landing touches its packages | [`prreview-real-github-test`](design-prreview-real-github-test.md) | darn · light | landing · Finalize | neve | `A [1]` | 14h<br>47m | fabric, shuttle, gate |
| T4 | **Board README lists machine accounts outside the hub's account_letters** | [`readme-accounts-hub-letters`](design-readme-accounts-hub-letters.md) | darn · light | Darn-Write | neve | `B [2]` | 18m<br>13m | board, claude |
| T5 | **Drift judge guard halts on the parent-review answer to the judge's own ask** | [`drift-judge-guard-ask-records`](design-drift-judge-guard-ask-records.md) | darn · light | Darn-Write | neve | `A [1]` | 18m<br>13m | drift |
| T9 | **claude-accounts reference matches per-session picks** | [`claude-accounts-doc-update`](design-claude-accounts-doc-update.md) | darn · docs | landing · Finalize | neve | `B [2]` | 13m<br>11m | docs, claude |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 1d<br>18h | claude, gate, testkit |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Remove dead Fabric.warpWorktreeDirty**<br>• Fabric.warpWorktreeDirty in internal/fabricengine/pull.go is reached by no main package | [`dead-warpworktreedirty`](design-dead-warpworktreedirty.md) | darn · light |  | 2 |  | 11h<br>47m | fabric |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize reruns a leaked-process failure and its spent-attempts halt names what happened** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn · light | T3 |  |  | 18m<br>13m | landing, gate |
| T7 | **Dobby reservations carry the first row kind and model, and D10 matches the code** | [`dobby-reserve-kind-model`](design-dobby-reserve-kind-model.md) | darn · light | T17<br>T12 |  |  | 50m<br>7m | dobby, claude |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) |  | 13m<br>13m | orch, shuttle |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) | T3 |  | 44m<br>14m | board, testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 4d<br>15h | weaver |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 36m<br>36m | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Orch resume can lose its run directory** | [`orch-resume-no-run-dir`](design-orch-resume-no-run-dir.md) |  | 50m<br>45m | orch |
