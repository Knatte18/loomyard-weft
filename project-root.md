# P0 Root: entries under no project

Rendered 2026-11-30 12:57 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting _off_ (hub-wide) · Window **next** · Max runs **6**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **P0 holds the hub value of beam settings, no separate hub default** | [`p0-is-the-hub-beam-value`](design-p0-is-the-hub-beam-value.md) | darn · solid | landing · Finalize | neve | 3h<br>1h | config, reconcile, board |
| T4 | **The tapestry implementer comment still names webster as the only value** | [`weaver-selectable-implementer`](design-weaver-selectable-implementer.md) | darn · speed | landing · Finalize | neve | 2h<br>2h | weaver, loom, config |
| T11 | **Bench the tuned Weaver again, with a review of the result** | [`weaver-bench-quality-review`](design-weaver-bench-quality-review.md) | darn · docs | Darn-Write | neve | 2h<br>1h | weaver, report |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light | Friction-Reflect | neve | 6h<br>4h |  |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Window placement overfills a desktop, leaves windows untiled and skips a desktop with room** | [`kwinplace-overfull-loose-windows`](design-kwinplace-overfull-loose-windows.md) | darn · solid |  | 2 | 1h<br>1h | desktop, termwindow |
| T8 | **board-policy skill still says tasks run loom unless the operator names darn** | [`board-policy-darn-default`](design-board-policy-darn-default.md) | darn · docs |  | 3 | 6m<br>5m | stencil |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Cut darn gate time: gate slot count and the Finalize full gate** | [`darn-gate-time-cut`](design-darn-gate-time-cut.md) | darn · solid |  |  | 1m<br>0m | gate, darn |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | 2h<br>2h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

## Bugs (7)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) |  | 2h<br>1h | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) |  | 3h<br>3h | shed, stencil |
| B3 |  | **A landing commit was reset off main 18 s after it was made** | [`landing-commit-reset-off-main`](design-landing-commit-reset-off-main.md) |  | 1h<br>1h | fabric, batten |
| B4 |  | **Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy** | [`hardcap-accept-refused-full`](design-hardcap-accept-refused-full.md) |  | 35m<br>35m | loom |
| B5 |  | **Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass** | [`plan-ahead-rename-old-side`](design-plan-ahead-rename-old-side.md) |  | 27m<br>27m | loom |
| B6 |  | **Orch and arbiter both decide the same review escalation** | [`inscope-refusal-still-records`](design-inscope-refusal-still-records.md) |  | 17m<br>0m | loom |
| B7 |  | **Moving beam keys off the board can race the prime commit across machines** | [`beam-move-board-drop-order`](design-beam-move-board-drop-order.md) | T1 | 15m<br>15m | config, board |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 2h<br>2h | config, landing |
| E2 |  | **Cut the fabric test code that fabric-core-pull-replay grew** | [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md) | T26 | 45m<br>45m | fabric, testkit |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>22h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 2d<br>1d | weaver, shed |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 2h<br>1h | webster |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 1d<br>23h | gate, fabric, loom |

## Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 2d<br>2m | shed, weaver |
