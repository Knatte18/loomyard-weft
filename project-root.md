# P0 Root: entries under no project

Rendered 2026-11-29 14:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (9)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) | motif | Discussion-Burler-Fix | neve | 22h<br>1h | gate, process, hibernate, slack |
| T4 | **Gate run logs and the Go build cache get a retention bound** | [`gate-disk-retention`](design-gate-disk-retention.md) | darn · light | Code-Burler-Fix | neve | 3h<br>1h | gate, cleanup |
| T8 | **Board README: queue numbers only on startable tasks, and a settings section** | [`board-readme-views`](design-board-readme-views.md) | darn · light | halted · Code-Bouncer | neve | 4h<br>1h | board, config |
| T9 | **docs/overview.md opening and lym loom --help text are stale** | [`overview-and-loom-help-stale`](design-overview-and-loom-help-stale.md) | darn · docs | landing · Finalize | neve | 1h<br>18m | docs, loom |
| T11 | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | darn · solid | Code-Burler-Fix | neve | 3h<br>1h | loom, board, fabric |
| T19 | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | darn · light | Code-Burler-Fix | neve | 3h<br>1h | dobby, tender, batten |
| T20 | **darn: writer timeout stops a progressing session with no prior notice** | [`writer-timeout-notice`](design-writer-timeout-notice.md) | darn · light | landing · Finalize | neve | 1h<br>1h | darn, shuttle |
| T32 | **lym config beam refuses autonomy=unattended: a loader decodes it as bool** | [`config-beam-refuses-unattended`](design-config-beam-refuses-unattended.md) | darn · light | starting · Worktree-Create | neve | 1h<br>18m | config, dobby |
| T33 | **lym batten overview uses about 29% of a core while it runs** | [`overview-pane-cpu`](design-overview-pane-cpu.md) | darn · light | starting · Worktree-Create | neve | 7m<br>6m | batten |

## Layer A (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | T19<br>T32 | 5 | 16h<br>18m | dobby, config, orch, heddle |
| T29 | **Agent sessions build Go without -trimpath, so their compile checks share no cache** | [`agent-builds-trimpath`](design-agent-builds-trimpath.md) | darn · light | T4 | 13 | 31m<br>18m | shuttle, gate |
| T30 | **Gate tier runs get a low CPUWeight so the desktop wins the CPU across cgroups** | [`gate-runs-low-cpuweight-scope`](design-gate-runs-low-cpuweight-scope.md) | darn · solid | T4 | 14 | 1h<br>18m | gate, process, reed |
| T31 | **darn writer asks its parent to run a reported failure test, which the orch never does** | [`darn-asks-parent-for-test-run`](design-darn-asks-parent-for-test-run.md) | darn · light | T20 | 15 | 1h<br>18m | darn, stencil |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Bench the Weaver tuning: start context, re-read tokens and test time per batch** | [`weaver-tuning-bench`](design-weaver-tuning-bench.md) | 1h<br>19m | weaver |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Enhancements (5)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Stale text left in the overview, lym help and Publish comments** | [`stale-overview-help-leftovers`](design-stale-overview-help-leftovers.md) |  | 15m<br>15m | docs |
| E2 |  | **Board README drops the queue number of a task an adopt hold holds** | [`readme-queue-adopt-hold`](design-readme-queue-adopt-hold.md) | T8 | 0m<br>0m | board |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 17h<br>2h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>23h | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 2h<br>46m | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 1d<br>1h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>46m | shed, weaver |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T6 | **Weaver tuning: Sonnet-first ladder, DAG batching, slim batch prompts, journal reads, own-package tests** | [`weaver-tuning`](design-weaver-tuning.md) | 2h<br>1h | weaver, stencil, gate |
