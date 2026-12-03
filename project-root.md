# P0 Root: entries under no project

Rendered 2026-12-03 08:36 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **off** · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize reruns a leaked-process failure and its spent-attempts halt names what happened** | [`landing-halt-fixes`](design-landing-halt-fixes.md) | darn · light | landing · Finalize | neve | `A [1]` | 55m<br>49m | landing, gate |
| T6 | **Study: wall time Weaver would save by running batches in parallel**<br>• Measure from landed Weaver runs the serial batch time against the batch-level and card-level critical paths | [`weaver-parallel-study`](design-weaver-parallel-study.md) | darn · docs | landing · Finalize | neve | `A [1]` | 15m<br>15m | weaver |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Study: where a jacquard run spends its implementer phase**<br>• Split Weaver and Webster batch time into agent turns, gates, gate fixers and waits; find what stalled kde-window-placement-build | [`implementer-time-breakdown`](design-implementer-time-breakdown.md) | darn · docs | T6 |  |  | 2m<br>2m | weaver, webster |
| T7 | **Dobby reservations carry the first row kind and model, and D10 matches the code** | [`dobby-reserve-kind-model`](design-dobby-reserve-kind-model.md) | darn · light | T12 |  |  | 1h<br>43m | dobby, claude |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **lym orch stop keeps the orch run directory until its resume** | [`orch-stop-keeps-run-dir`](design-orch-stop-keeps-run-dir.md) |  | 50m<br>50m | orch, shuttle |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 1h<br>14m | board, testkit |
| E5 |  | **Remove the uncalled fabricengine createArchiveTag** | [`dead-createarchivetag`](design-dead-createarchivetag.md) |  |  | 14m<br>14m | fabric |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 1h<br>1h | claude, shuttle |
