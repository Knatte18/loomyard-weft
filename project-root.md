# P0 Root: entries under no project

Rendered 2026-11-29 13:07 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) | motif | Discussion-Burler-Review | neve | 21h<br>37m | gate, process, hibernate, slack |
| T3 | **Gate test runs at low CPU priority and write no core dumps** | [`gate-run-hygiene`](design-gate-run-hygiene.md) | darn · light | Code-Burler-Fix | neve | 1h<br>30m | gate, process, testkit |
| T5 | **TestFailBatch builds its own git repository, and the verify parser survives interleaved output** | [`webster-test-fixes`](design-webster-test-fixes.md) | darn · light | Code-Burler-Review | neve | 49m<br>30m | webster, gate |
| T6 | **Weaver tuning: Sonnet-first ladder, DAG batching, slim batch prompts, journal reads, own-package tests** | [`weaver-tuning`](design-weaver-tuning.md) | darn · solid | Darn-Write | neve | 1h<br>30m | weaver, stencil, gate |
| T10 | **Flaky test: battencli landed-pair readopt subtest depends on another test registering the Bolt replayer** | [`readopt-test-needs-replayer`](design-readopt-test-needs-replayer.md) | darn · light | starting · Worktree-Create | neve | 37m<br>30m | batten, testkit |

## Ready (5)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Board README: queue numbers only on startable tasks, and a settings section** | [`board-readme-views`](design-board-readme-views.md) | darn · light |  | 9 | 2h<br>30m | board, config |
| T9 | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md)<br>[Sketch](decision-recorded-llm-session-standin.md) | raddle |  | 11 | 19h<br>18m | testkit |
| T11 | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | darn · solid |  | 6 | 1h<br>30m | loom, board, fabric |
| T19 | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | darn · light |  | 7 | 2h<br>30m | dobby, tender, batten |
| T20 | **darn: writer timeout stops a progressing session with no prior notice** | [`writer-timeout-notice`](design-writer-timeout-notice.md) | darn · light |  | 8 | 37m<br>30m | darn, shuttle |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate run logs and the Go build cache get a retention bound** | [`gate-disk-retention`](design-gate-disk-retention.md) | darn · light | T3 | 5 | 2h<br>29m | gate, cleanup |
| T21 | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | darn · light | T19 | 10 | 15h<br>27m | dobby, config, orch, heddle |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Bench the Weaver tuning: start context, re-read tokens and test time per batch** | [`weaver-tuning-bench`](design-weaver-tuning-bench.md) | 2m<br>2m | weaver |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Enhancements (4)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **docs/overview.md opening and lym loom --help text are stale** | [`overview-and-loom-help-stale`](design-overview-and-loom-help-stale.md) |  | 17m<br>17m | docs, loom |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 15h<br>1h | weaver |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>21h | weaver, shed |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 49m<br>49m | gate, fabric, loom |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 1d<br>18m | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>1h | shed, weaver |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T13 | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) | 6h<br>2h | testkit, landing |
