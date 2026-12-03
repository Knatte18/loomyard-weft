# P0 Root: entries under no project

Rendered 2026-12-03 07:12 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **A** · Tasks' account **A**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A network-tier test runs the PR-review verb against real GitHub when its code changes**<br>• Finalize runs a real-GitHub end-to-end test of the PR-review verb only when a landing touches its packages | [`prreview-real-github-test`](design-prreview-real-github-test.md) | darn · light | starting · Worktree-Create | neve |  | 13h<br>0m | fabric, shuttle, gate |
| T6 | **Orch resume can lose its run directory** | [`orch-resume-no-run-dir`](design-orch-resume-no-run-dir.md) | darn · light | starting · Worktree-Create | neve |  | 3m<br>0m | orch |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Issue-read tests drop their hand-written GitHub servers**<br>• intake-agent-guard added trustServer and GET /user to the hand-written GitHub stand-ins; the sweep covers them | [`intake-github-stand-ins`](design-intake-github-stand-ins.md) | darn · solid |  | 1 |  | 11h<br>0m | board, testkit |
| T4 | **beamcli re-exec test leaks a pusher** | [`beamcli-reexec-pusher-leak`](design-beamcli-reexec-pusher-leak.md) | darn · light |  | 2 |  | 7m<br>0m | dobby, testkit |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Remove dead Fabric.warpWorktreeDirty**<br>• Fabric.warpWorktreeDirty in internal/fabricengine/pull.go is reached by no main package | [`dead-warpworktreedirty`](design-dead-warpworktreedirty.md) | darn · light | T24 |  |  | 10h<br>0m | fabric |
| T17 | **Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins** | [`usage-limit-recording`](design-usage-limit-recording.md) | darn · light | T30 |  |  | 1d<br>17h | claude, gate, testkit |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Dobby reservations carry the first row kind and model** | [`dobby-reserve-kind-model`](design-dobby-reserve-kind-model.md) | darn · light | T30<br>T17 |  |  | 3m<br>0m | dobby, claude |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E3 | L | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  |  | 4d<br>14h | weaver |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Status line records the row name as its kind** | [`status-line-row-kind`](design-status-line-row-kind.md) |  | 11h<br>10h | shuttle |
