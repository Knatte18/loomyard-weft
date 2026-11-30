# P0 Root: entries under no project

Rendered 2026-11-30 08:30 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **unattended** · PR setting _off_ (hub-wide) · Window **next** · Max runs **8**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Finalize waits briefly to gather a landing batch** | [`landing-batch-gather-window`](design-landing-batch-gather-window.md) | darn · solid | Darn-Write | neve | 51m<br>47m | landing, gate |
| T3 | **A hub-wide cap on runs in flight across the prime and every beam** | [`hub-wide-max-runs`](design-hub-wide-max-runs.md) | darn · light | Code-Burler-Fix | neve | 1h<br>1h | dobby, config |
| T11 | **KDE desktops: beams keep their desktop across restarts, runs land on the run desktop, and it retiles itself** | [`kde-desktop-placement`](design-kde-desktop-placement.md) | darn · solid | Code-Burler-Fix | neve | 1h<br>1h | desktop, termwindow |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | Code-Burler-Fix | neve | 1d<br>18h | dobby, config, orch, heddle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) | darn · light |  | 1 | 18h<br>0m | docs |

## Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 12d<br>12d | shuttle |

## Bugs (8)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Trace why a running run shows waiting on nothing while nothing happens** | [`waiting-on-nothing-cause`](design-waiting-on-nothing-cause.md) |  | 15m<br>15m | loom, cli |
| B2 |  | **darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1** | [`darn-asks-parent-deferred-428132`](design-darn-asks-parent-deferred-428132.md) |  | 1h<br>1h |  |
| B3 |  | **Weaver batches peak above the context budget their estimates stay under** | [`weaver-batch-budget-overrun`](design-weaver-batch-budget-overrun.md) |  | 15m<br>15m | weaver, webster |
| B4 |  | **A githubclient test failed once in a plan verify and passed on rerun** | [`githubclient-flaky-test`](design-githubclient-flaky-test.md) |  | 15m<br>15m | testkit |
| B5 |  | **Window placement keeps other hubs lym windows tiled on a shared desktop** | [`kwinplace-shared-desktop-hubs`](design-kwinplace-shared-desktop-hubs.md) | T11 | 3m<br>3m | desktop |
| B6 |  | **Burler reviewer's fix key can require a parent message the fixer is forbidden to send** | [`burler-fix-key-parent-message`](design-burler-fix-key-parent-message.md) |  | 0m<br>0m | burler, stencil |
| B7 |  | **Batch gate fails in testkit/tmuxrec on leftover processes named after reedcli tests** | [`tmuxrec-leftover-reedcli-procs`](design-tmuxrec-leftover-reedcli-procs.md) |  | 0m<br>0m | testkit, reed |
| B8 |  | **batten run reports origin unreachable when the task branch tip is a corrupt git object** | [`batten-corrupt-object-error`](design-batten-corrupt-object-error.md) |  | 0m<br>0m | batten, git |

## Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Batch recorded done leaves no record of a batch gate that exited 1 on an unrelated failure** | [`batch-report-unrelated-gate-fail`](design-batch-report-unrelated-gate-fail.md) |  | 0m<br>0m | webster, report |
| E2 |  | **burler fixer is not told to check a changed test still fails with the defect in place** | [`fixer-test-fails-on-defect`](design-fixer-test-fails-on-defect.md) |  | 0m<br>0m | burler, stencil |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 1d<br>17h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>1d | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 20h<br>18h | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 2d<br>19h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>18h | shed, weaver |
