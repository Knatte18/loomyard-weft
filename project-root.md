# P0 Root: entries under no project

Rendered 2026-11-29 12:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) | motif | Discussion-Burler-Review | neve | 18h<br>2h | testkit |
| T12 | **Bring the repository README up to date** | [`readme-refresh-module-layers`](design-readme-refresh-module-layers.md) | darn · docs | Darn-Write | neve | 2h<br>2h | docs |
| T13 | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) | darn · light | Darn-Write | neve | 5h<br>1h | testkit, landing |
| T18 | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | darn · light | Code-Burler-Fix | neve | 21h<br>6h | dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) | motif |  | 6 | 20h<br>0m | gate, process, hibernate, slack |

## Research (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Bugs (6)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | 1h<br>1h | dobby, tender, batten |
| B2 |  | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | 1h<br>1h | loom, board, fabric |
| B3 |  | **Test runs write hundreds of dash core dumps a day** | [`tests-dump-core-files`](design-tests-dump-core-files.md) | 34m<br>34m | gate, testkit |
| B4 |  | **TestFailBatch fails outside a git checkout** | [`failbatch-test-needs-git`](design-failbatch-test-needs-git.md) | 12m<br>12m | webster, gate |
| B5 |  | **Flaky test: battencli landed-pair readopt subtest depends on another test registering the Bolt replayer** | [`readopt-test-needs-replayer`](design-readopt-test-needs-replayer.md) | 0m<br>0m | batten, testkit |
| B6 |  | **Verify failure parser loses the failing test name when gate test output interleaves packages** | [`verify-parse-interleaved`](design-verify-parse-interleaved.md) | 0m<br>0m | webster, gate |

## Enhancements (15)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **The board README shows a queue number only on a task that can start** | [`readme-queue-number-ready-only`](design-readme-queue-number-ready-only.md) |  | 2h<br>2h | board |
| E2 |  | **Gate run logs under Bolt are kept forever** | [`gate-runs-retention`](design-gate-runs-retention.md) |  | 1h<br>1h | gate, cleanup |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 15h<br>40m | weaver |
| E4 |  | **The Go build cache grows by about 130 GB a day under the gates** | [`go-build-cache-bound`](design-go-build-cache-bound.md) |  | 1h<br>1h | gate, cleanup |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>21h | weaver, shed |
| E6 |  | **A Weaver batch reads only its own slice of the plan and record** | [`weaver-batch-reads-own-slice`](design-weaver-batch-reads-own-slice.md) |  | 58m<br>58m | weaver, stencil |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) |  | 14h<br>14h | dobby, config, orch, heddle |
| E8 |  | **Weaver default ladder starts at sonnet medium, no Haiku** | [`weaver-ladder-sonnet-first`](design-weaver-ladder-sonnet-first.md) |  | 57m<br>56m | weaver |
| E9 |  | **Weaver batches cards by shared files across the card DAG, not only in a row** | [`weaver-dag-batching`](design-weaver-dag-batching.md) |  | 53m<br>53m | weaver |
| E10 |  | **A Weaver batch passes on what it found in the code, so the next one reads less again** | [`weaver-journal-carries-reads`](design-weaver-journal-carries-reads.md) |  | 53m<br>53m | weaver, stencil |
| E11 |  | **A Weaver batch tests only the packages its cards change** | [`weaver-batch-tests-own-packages`](design-weaver-batch-tests-own-packages.md) |  | 53m<br>53m | weaver, gate |
| E12 |  | **Gate test runs at low CPU priority so the desktop stays responsive** | [`gate-runs-at-low-priority`](design-gate-runs-at-low-priority.md) |  | 34m<br>34m | gate, process |
| E13 |  | **The Bolt README shows the settings an operator acts on, per beam** | [`bolt-readme-settings-section`](design-bolt-readme-settings-section.md) |  | 32m<br>32m | board, config |
| E14 |  | **Gate wall time is one package long: split fabricengine and loomcli tests** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | T28 | 12m<br>12m | gate, fabric, loom |
| E15 |  | **darn: writer timeout stops a progressing session with no prior notice** | [`writer-timeout-notice`](design-writer-timeout-notice.md) |  | 0m<br>0m | darn, shuttle |

## Features (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | 1d<br>1d | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) | 1d<br>40m | shed, weaver |
