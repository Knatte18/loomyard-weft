# P0 Root: entries under no project

Rendered 2026-12-03 08:17 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Remove dead Fabric.warpWorktreeDirty**<br>• Fabric.warpWorktreeDirty in internal/fabricengine/pull.go is reached by no main package | [`dead-warpworktreedirty`](design-dead-warpworktreedirty.md) | darn · light | Friction-Reflect | neve | `A [1]` | 11h<br>1h | fabric |
| T2 | **Finalize reruns a leaked-process failure and its spent-attempts halt names what happened** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn · light | Darn-Write | neve | `B [2]` | 36m<br>30m | landing, gate |
| T4 | **Board README lists machine accounts outside the hub's account_letters** | [`readme-accounts-hub-letters`](design-readme-accounts-hub-letters.md) | darn · light | landing · Finalize | neve | `B [2]` | 36m<br>30m | board, claude |
| T5 | **Drift judge guard halts on the parent-review answer to the judge's own ask** | [`drift-judge-guard-ask-records`](design-drift-judge-guard-ask-records.md) | darn · light | landing · Finalize | neve | `A [1]` | 36m<br>30m | drift |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Dobby reservations carry the first row kind and model, and D10 matches the code** | [`dobby-reserve-kind-model`](design-dobby-reserve-kind-model.md) | darn · light | T12 |  |  | 1h<br>24m | dobby, claude |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) |  | 30m<br>30m | orch, shuttle |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 1h<br>31m | board, testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 4d<br>15h | weaver |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 53m<br>53m | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) |  | 1d<br>18h | claude, gate, testkit |
