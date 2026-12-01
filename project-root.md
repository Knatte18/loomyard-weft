# P0 Root: entries under no project

Rendered 2026-12-01 08:11 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **next** · Max runs **5**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 1d<br>23h |  |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A board entry names the Claude account its run uses, inherited through projects** | [`board-entry-claude-account`](design-board-entry-claude-account.md)<br>[Sketch](decision-board-entry-claude-account.md) | raddle |  | 1 | 1h<br>0m | board, claude, batten, dobby |

## Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 21h<br>19h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

## Bugs (14)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) | 22h<br>1h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) | 22h<br>22h | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) | 20h<br>20h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) | 19h<br>19h | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) | 19h<br>19h | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) | 19h<br>19h | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) | 19h<br>19h | config, board |
| B8 |  | **Parked goto with an undecodable plan-ahead record names a way forward that fails** | [`parked-goto-undecodable-record`](design-parked-goto-undecodable-record.md) | 16h<br>16h | loom |
| B9 |  | **A beam value left in the default file can still fail a config load** | [`default-beam-value-fails-load`](design-default-beam-value-fails-load.md) | 16h<br>16h | config |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) | 15h<br>15h | shuttle, pattern |
| B11 |  | **A parked run holds no hub slot, and its resume takes one under both caps** | [`parked-run-hub-slot`](design-parked-run-hub-slot.md) | 15h<br>15h | dobby, batten |
| B12 |  | **A paused parked run can be resumed** | [`paused-parked-run-resume`](design-paused-parked-run-resume.md) | 15h<br>15h | dobby, tender |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) | 13h<br>13h | desktop, termwindow |
| B15 |  | **Remove the unreached gateslot.WithTestCacheOff** | [`gate-with-test-cache-off-dead`](design-gate-with-test-cache-off-dead.md) | 12h<br>12h | gate |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 22h<br>13h | config, landing |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 14h<br>12h | gate, landing |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 2d<br>1d | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 15h<br>15h | config, loom, weaver, webster |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>2d | weaver, shed |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 21h<br>15h | webster |

## Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **A Claude account number means the same login on every machine** | [`account-number-same-login`](design-account-number-same-login.md) | T1 | 0m<br>0m | claude |
| F3 |  | **Show the quota use of each Claude account where the operator looks** | [`account-quota-in-overview`](design-account-quota-in-overview.md) | T1 | 55m<br>55m | claude, batten |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 2d<br>14h | shed, weaver |
