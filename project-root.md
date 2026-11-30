# P0 Root: entries under no project

Rendered 2026-11-30 09:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting _off_ (hub-wide) · Window **next** · Max runs **8**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Finalize waits briefly to gather a landing batch** | [`landing-batch-gather-window`](design-landing-batch-gather-window.md) | darn · solid | Code-Burler-Fix | neve | 1h<br>1h | landing, gate |
| T3 | **A hub-wide cap on runs in flight across the prime and every beam** | [`hub-wide-max-runs`](design-hub-wide-max-runs.md) | darn · light | landing · Finalize | neve | 2h<br>2h | dobby, config |
| T8 | **Webster batches: estimates that match peak context, and a record of a batch gate red on an unrelated failure** | [`webster-batch-budget-gate-record`](design-webster-batch-budget-gate-record.md) | darn · solid | Darn-Write | neve | 1h<br>1h | weaver, webster, report |
| T10 | **Trace why a running run shows waiting on nothing while nothing happens** | [`waiting-on-nothing-cause`](design-waiting-on-nothing-cause.md) | darn · light | starting · Worktree-Create | neve | 1h<br>1h | loom, cli |

## Ready (5)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **A githubclient test failed once in a plan verify and passed on rerun** | [`githubclient-flaky-test`](design-githubclient-flaky-test.md) | darn · light |  | 1 | 1h<br>1h | testkit |
| T30 | **Batch gate fails in testkit/tmuxrec on leftover processes named after reedcli tests** | [`tmuxrec-leftover-reedcli-procs`](design-tmuxrec-leftover-reedcli-procs.md) | darn · light |  | 2 | 1h<br>1h | testkit, reed |
| T31 | **batten run reports origin unreachable when the task branch tip is a corrupt git object** | [`batten-corrupt-object-error`](design-batten-corrupt-object-error.md) | darn · light |  | 3 | 1h<br>1h | batten, git |
| T32 | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) | darn · light |  | 4 | 2h<br>1h |  |
| T33 | **Window placement keeps other hubs lym windows tiled on a shared desktop** | [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md) | darn · light |  | 5 | 1h<br>1h | desktop |

## Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Run watch flags an arbiter that never started** | [`arbiter-spawn-watch`](design-arbiter-spawn-watch.md) | 9m<br>9m | arbiter, dobby, shed |
| B2 |  | **Closed-scope review brief names the bug-entry decision exception** | [`closed-scope-brief-bug-entries`](design-closed-scope-brief-bug-entries.md) | 0m<br>0m | shed, stencil |

## Enhancements (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>18h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 21h<br>19h | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 2d<br>14m | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>19h | shed, weaver |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T4 | **Burler fixer stencil: no forbidden parent message in a fix key, and changed tests shown red on the defect** | [`burler-fixer-stencil-fixes`](design-burler-fixer-stencil-fixes.md) | 1h<br>1h | burler, stencil |
