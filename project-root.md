# P0 Root: entries under no project

Rendered 2026-11-30 19:46 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **next** · Max runs **5**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 12h<br>11h |  |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Dobby sits idle up to 30 s between every two passes of a run** | [`dobby-idle-between-passes`](design-dobby-idle-between-passes.md) | darn · light |  | 1 | 26m<br>21m | dobby |

## Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 9h<br>6h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 13d<br>13d | shuttle |

## Bugs (14)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) | 9h<br>7h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) | 10h<br>10h | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) | 8h<br>8h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) | 7h<br>7h | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) | 7h<br>7h | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) | 7h<br>6h | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) | 7h<br>7h | config, board |
| B8 |  | **Parked goto with an undecodable plan-ahead record names a way forward that fails** | [`parked-goto-undecodable-record`](design-parked-goto-undecodable-record.md) | 4h<br>4h | loom |
| B9 |  | **A beam value left in the default file can still fail a config load** | [`default-beam-value-fails-load`](design-default-beam-value-fails-load.md) | 4h<br>4h | config |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) | 3h<br>3h | shuttle, pattern |
| B11 |  | **A parked run holds no hub slot, and its resume takes one under both caps** | [`parked-run-hub-slot`](design-parked-run-hub-slot.md) | 2h<br>2h | dobby, batten |
| B12 |  | **A paused parked run can be resumed** | [`paused-parked-run-resume`](design-paused-parked-run-resume.md) | 2h<br>2h | dobby, tender |
| B13 |  | **A run window opened on desktop B4 while B3 had room** | [`window-wrong-desktop`](design-window-wrong-desktop.md) | 1h<br>1h | desktop, termwindow |
| B15 |  | **Remove the unreached gateslot.WithTestCacheOff** | [`gate-with-test-cache-off-dead`](design-gate-with-test-cache-off-dead.md) | 5m<br>5m | gate |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 9h<br>48m | config, landing |
| E2 |  | **A whole tier0 run on main beside narrowed landings**<br>• Finalize narrows tier0 on a moved parent, and nothing runs tier0 whole on main on a schedule | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) |  | 1h<br>5m | gate, landing |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>1d | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 3h<br>3h | config, loom, weaver, webster |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>2d | weaver, shed |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 9h<br>3h | webster |

## Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 2d<br>2h | shed, weaver |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T1 | **Run watch reports every landing; only land_notice should** | [`run-watch-no-landed-line`](design-run-watch-no-landed-line.md) | 45m<br>41m | dobby |
