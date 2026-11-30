# P0 Root: entries under no project

Rendered 2026-11-30 09:11 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting _off_ (hub-wide) · Window **next** · Max runs **8**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Finalize waits briefly to gather a landing batch** | [`landing-batch-gather-window`](design-landing-batch-gather-window.md) | darn · solid | Code-Burler-Fix | neve | 1h<br>1h | landing, gate |
| T2 | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) | darn · light | Friction-Reflect | neve | 18h<br>42m | docs |
| T3 | **A hub-wide cap on runs in flight across the prime and every beam** | [`hub-wide-max-runs`](design-hub-wide-max-runs.md) | darn · light | halted · Code-Bouncer | neve | 2h<br>1h | dobby, config |
| T4 | **Burler fixer stencil: no forbidden parent message in a fix key, and changed tests shown red on the defect** | [`burler-fixer-stencil-fixes`](design-burler-fixer-stencil-fixes.md) | darn · solid | Darn-Write | neve | 41m<br>40m | burler, stencil |

## Ready (6)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Webster batches: estimates that match peak context, and a record of a batch gate red on an unrelated failure** | [`webster-batch-budget-gate-record`](design-webster-batch-budget-gate-record.md) | darn · solid |  | 1 | 56m<br>40m | weaver, webster, report |
| T29 | **A githubclient test failed once in a plan verify and passed on rerun** | [`githubclient-flaky-test`](design-githubclient-flaky-test.md) | darn · light |  | 2 | 56m<br>40m | testkit |
| T30 | **Batch gate fails in testkit/tmuxrec on leftover processes named after reedcli tests** | [`tmuxrec-leftover-reedcli-procs`](design-tmuxrec-leftover-reedcli-procs.md) | darn · light |  | 3 | 41m<br>40m | testkit, reed |
| T31 | **batten run reports origin unreachable when the task branch tip is a corrupt git object** | [`batten-corrupt-object-error`](design-batten-corrupt-object-error.md) | darn · light |  | 4 | 41m<br>40m | batten, git |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light |  | 5 | 2h<br>40m |  |
| T33 | **Window placement keeps other hubs lym windows tiled on a shared desktop** | [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md) | darn · light |  | 6 | 44m<br>40m | desktop |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Trace why a running run shows waiting on nothing while nothing happens** | [`waiting-on-nothing-cause`](design-waiting-on-nothing-cause.md) | darn · light | T2 |  | 56m<br>40m | loom, cli |

## Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

## Enhancements (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>18h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 20h<br>19h | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 2d<br>20h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>19h | shed, weaver |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T11 | **KDE desktops: beams keep their desktop across restarts, runs land on the run desktop, and it retiles itself** | [`kde-desktop-placement`](design-kde-desktop-placement.md) | 2h<br>2h | desktop, termwindow |
