# P0 Root: entries under no project

Rendered 2026-11-30 10:20 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting _off_ (hub-wide) · Window **next** · Max runs **8**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Study: which kernel brings Landlock ABI 9 and how Neve gets it** | [`landlock-abi9-kernel-study`](design-landlock-abi9-kernel-study.md) | darn · docs | landing · Finalize | neve | 30m<br>30m | docs |
| T8 | **Webster batches: estimates that match peak context, and a record of a batch gate red on an unrelated failure** | [`webster-batch-budget-gate-record`](design-webster-batch-budget-gate-record.md) | darn · solid | Code-Burler-Review | neve | 2h<br>1h | weaver, webster, report |
| T10 | **Trace why a running run shows waiting on nothing while nothing happens** | [`waiting-on-nothing-cause`](design-waiting-on-nothing-cause.md) | darn · light | landing · Finalize | neve | 2h<br>1h | loom, cli |
| T29 | **A githubclient test failed once in a plan verify and passed on rerun** | [`githubclient-flaky-test`](design-githubclient-flaky-test.md) | darn · light | Code-Burler-Fix | neve | 2h<br>1h | testkit |

## Ready (5)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **P0 holds the hub value of beam settings, no separate hub default** | [`p0-is-the-hub-beam-value`](design-p0-is-the-hub-beam-value.md) | darn · solid |  | 5 | 45m<br>22m | config, reconcile, board |
| T30 | **Batch gate fails in testkit/tmuxrec on leftover processes named after reedcli tests** | [`tmuxrec-leftover-reedcli-procs`](design-tmuxrec-leftover-reedcli-procs.md) | darn · light |  | 1 | 1h<br>1h | testkit, reed |
| T31 | **batten run reports origin unreachable when the task branch tip is a corrupt git object** | [`batten-corrupt-object-error`](design-batten-corrupt-object-error.md) | darn · light |  | 2 | 1h<br>1h | batten, git |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light |  | 3 | 3h<br>1h |  |
| T33 | **Window placement keeps other hubs lym windows tiled on a shared desktop** | [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md) | darn · light |  | 4 | 1h<br>1h | desktop |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **The tapestry implementer comment still names webster as the only value** | [`weaver-selectable-implementer`](design-weaver-selectable-implementer.md) | darn · speed |  |  | 11m<br>0m | weaver, loom, config |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) | 2m<br>2m | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **A loomcli smoke test failed once on a git index.lock left in its rig** | [`smoke-bootstrap-index-lock-flake`](design-smoke-bootstrap-index-lock-flake.md) | 13m<br>13m | testkit |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) | 46m<br>46m | shed, stencil |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Drop merge-in from the settable beam.pull_request values** | [`pull-request-drop-merge-in`](design-pull-request-drop-merge-in.md) |  | 14m<br>14m | config, landing |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>19h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E6 |  | **Bench the tuned Weaver again, with a review of the result** | [`weaver-bench-quality-review`](design-weaver-bench-quality-review.md) |  | 11m<br>11m | weaver, report |
| E7 |  | **Webster batches by dependency and shared code, not only adjacent cards** | [`webster-dag-style-batching`](design-webster-dag-style-batching.md) |  | 2m<br>2m | webster |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 22h<br>20h | gate, fabric, loom |

## Features (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>20h | shed, weaver |
