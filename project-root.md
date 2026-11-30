# P0 Root: entries under no project

Rendered 2026-11-30 17:16 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window **next** · Max runs **4**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Study what uses the CPU in gate runs and how to cut test time** | [`gate-cpu-study`](design-gate-cpu-study.md) | darn · docs | Darn-Write | neve | 23m<br>23m | gate, testkit |
| T6 | **Cut darn gate time: gate slot count and the Finalize full gate** | [`darn-gate-time-cut`](design-darn-gate-time-cut.md) | darn · solid | Code-Burler-Fix | neve | 4h<br>4h | gate, darn |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 10h<br>8h |  |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | darn · light | T27<br>T28 |  | 5h<br>13m | fabric, testkit |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T28<br>T8 |  | 1d<br>13m | gate, fabric, loom |

## Research (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | T37 | 6h<br>4h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 12d<br>12d | shuttle |

## Bugs (12)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 7h<br>5h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) |  | 7h<br>7h | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) |  | 5h<br>5h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) |  | 4h<br>4h | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 4h<br>4h | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) |  | 4h<br>4h | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) |  | 4h<br>4h | config, board |
| B8 |  | **Parked goto with an undecodable plan-ahead record names a way forward that fails** | [`parked-goto-undecodable-record`](design-parked-goto-undecodable-record.md) |  | 1h<br>1h | loom |
| B9 |  | **A beam value left in the default file can still fail a config load** | [`default-beam-value-fails-load`](design-default-beam-value-fails-load.md) |  | 1h<br>1h | config |
| B10 |  | **Fix the launch-manifest-parity review findings left on main** | [`manifest-parity-review-leftovers`](design-manifest-parity-review-leftovers.md) |  | 47m<br>47m | shuttle, pattern |
| B11 |  | **A parked run holds no hub slot, and its resume takes one under both caps** | [`parked-run-hub-slot`](design-parked-run-hub-slot.md) | T24 | 17m<br>17m | dobby, batten |
| B12 |  | **A paused parked run can be resumed** | [`paused-parked-run-resume`](design-paused-parked-run-resume.md) | T24 | 17m<br>17m | dobby, tender |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 7h<br>7h | config, landing |
| E2 |  | **Bring back per-tier test binaries through build tags**<br>• Undo one test binary per package (6c5727df0) if gate-cpu-study confirms it slowed the gates | [`tier-build-tags-back`](design-tier-build-tags-back.md) | T1 | 0m<br>0m | gate, testkit |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>1d | weaver |
| E4 |  | **Name recipe config files after motif and jacquard** | [`recipe-config-by-recipe`](design-recipe-config-by-recipe.md) |  | 43m<br>41m | config, loom, weaver, webster |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>2d | weaver, shed |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 6h<br>36m | webster |

## Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 2d<br>1h | shed, weaver |
