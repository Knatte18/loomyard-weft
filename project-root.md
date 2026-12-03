# P0 Root: entries under no project

Rendered 2026-12-03 07:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A network-tier test runs the PR-review verb against real GitHub when its code changes**<br>• Finalize runs a real-GitHub end-to-end test of the PR-review verb only when a landing touches its packages | [`prreview-real-github-test`](design-prreview-real-github-test.md) | darn · light | Describe | neve | `A [1]` | 14h<br>32m | fabric, shuttle, gate |
| T6 | **Orch resume can lose its run directory** | [`orch-resume-no-run-dir`](design-orch-resume-no-run-dir.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 34m<br>29m | orch |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | Darn-Write | neve | `A [1]` | 1d<br>18h | claude, gate, testkit |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Remove dead Fabric.warpWorktreeDirty**<br>• Fabric.warpWorktreeDirty in internal/fabricengine/pull.go is reached by no main package | [`dead-warpworktreedirty`](design-dead-warpworktreedirty.md) | darn · light | T24 |  |  | 10h<br>32m | fabric |
| T7 | **Dobby reservations carry the first row kind and model, and D10 matches the code** | [`dobby-reserve-kind-model`](design-dobby-reserve-kind-model.md) | darn · light | T17 |  |  | 34m<br>21m | dobby, claude |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Landing gate does not rerun a leaked-process package failure, so a flaky leak halts Finalize** | [`landing-rerun-leaked-process`](design-landing-rerun-leaked-process.md) |  | 3m<br>3m | landing, gate |
| B2 |  | **Finalize spent-attempts halt reports an empty fixer commit range and blames a failure no fixer saw** | [`finalize-halt-fixer-range`](design-finalize-halt-fixer-range.md) |  | 2m<br>2m | landing |
| B3 |  | **Board README lists machine accounts outside the hub's account_letters** | [`readme-accounts-hub-letters`](design-readme-accounts-hub-letters.md) |  | 2m<br>2m | board, claude |
| B4 |  | **Drift judge guard halts on the parent-review answer to the judge's own ask** | [`drift-judge-guard-ask-records`](design-drift-judge-guard-ask-records.md) |  | 2m<br>2m | drift |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) | T3 |  | 29m<br>14m | board, testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 4d<br>14h | weaver |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 20m<br>20m | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Issue-read tests drop their hand-written GitHub servers**<br>• intake-agent-guard added trustServer and GET /user to the hand-written GitHub stand-ins; the sweep covers them | [`intake-github-stand-ins`](design-intake-github-stand-ins.md) |  | 12h<br>32m | board, testkit |
