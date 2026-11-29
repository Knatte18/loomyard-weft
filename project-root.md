# P0 Root: entries under no project

Rendered 2026-11-29 14:41 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (6)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate run logs and the Go build cache get a retention bound** | [`gate-disk-retention`](design-gate-disk-retention.md) | darn · light | Code-Burler-Fix | neve | 3h<br>2h | gate, cleanup |
| T8 | **Board README: queue numbers only on startable tasks, and a settings section** | [`board-readme-views`](design-board-readme-views.md) | darn · light | Code-Burler-Fix | neve | 4h<br>2h | board, config |
| T11 | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | darn · solid | Code-Burler-Fix | neve | 3h<br>2h | loom, board, fabric |
| T19 | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | darn · light | landing · Finalize | neve | 3h<br>2h | dobby, tender, batten |
| T32 | **lym config beam refuses autonomy=unattended: a loader decodes it as bool** | [`config-beam-refuses-unattended`](design-config-beam-refuses-unattended.md) | darn · light | Darn-Write | neve | 1h<br>30m | config, dobby |
| T33 | **lym batten overview uses about 29% of a core while it runs** | [`overview-pane-cpu`](design-overview-pane-cpu.md) | darn · light | Darn-Write | neve | 19m<br>18m | batten |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T31 | **darn writer asks its parent to run a reported failure test, which the orch never does** | [`darn-asks-parent-for-test-run`](design-darn-asks-parent-for-test-run.md) | darn · light |  | 14 | 1h<br>30m | darn, stencil |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | T19<br>T32 | 5 | 16h<br>30m | dobby, config, orch, heddle |
| T29 | **Agent sessions build Go without -trimpath, so their compile checks share no cache** | [`agent-builds-trimpath`](design-agent-builds-trimpath.md) | darn · light | T4 | 13 | 43m<br>30m | shuttle, gate |
| T30 | **Gate tier runs get a low CPUWeight so the desktop wins the CPU across cgroups** | [`gate-runs-low-cpuweight-scope`](design-gate-runs-low-cpuweight-scope.md) | darn · solid | T4 | 15 | 1h<br>30m | gate, process, reed |

## Sketches (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| S1 |  | **Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md)<br>[Sketch](decision-remote-gate-farm.md) | 23h<br>3m | gate, process, hibernate, slack |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Bench the Weaver tuning: start context, re-read tokens and test time per batch** | [`weaver-tuning-bench`](design-weaver-tuning-bench.md) | 1h<br>31m | weaver |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) |  | 27m<br>27m | docs |
| E2 |  | **Board README drops the queue number of a task an adopt hold holds** | [`readme-queue-adopt-hold`](design-readme-queue-adopt-hold.md) | T8 | 11m<br>11m | board |
| E3 |  | **Weaver runs independent batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 17h<br>0m | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>23h | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 2h<br>58m | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 1d<br>1h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>58m | shed, weaver |

## Done (2)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T9 | **docs/overview.md opening and lym loom --help text are stale** | [`overview-and-loom-help-stale`](design-overview-and-loom-help-stale.md) | 1h<br>30m | docs, loom |
| T20 | **darn: writer timeout stops a progressing session with no prior notice** | [`writer-timeout-notice`](design-writer-timeout-notice.md) | 2h<br>2h | darn, shuttle |
