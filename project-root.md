# P0 Root: entries under no project

Rendered 2026-11-29 12:14 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Bench gate tier1 and tier2 on Septim with all cores and honest warm runs** | [`septim-gate-bench`](design-septim-gate-bench.md) | darn · docs | Darn-Write | neve | 17m<br>17m | gate |
| T8 | **machinecli start tests drive the real kwinplace.Spawn through a recording wrapper** | [`machinecli-real-kwinplace-test`](design-machinecli-real-kwinplace-test.md) | darn · light | Code-Burler-Fix | neve | 18h<br>2h | testkit, termwindow |
| T9 | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) | motif | Discussion-Burler-Review | neve | 18h<br>2h | testkit |
| T11 | **Run watch sends one line per normal landing, not two** | [`run-watch-quiet-landings`](design-run-watch-quiet-landings.md) | darn · light | Friction-Reflect | neve | 14h<br>5h | dobby |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Bring the repository README up to date** | [`readme-refresh-module-layers`](design-readme-refresh-module-layers.md) | darn · docs |  | 6 | 1h<br>1h | docs |
| T13 | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) | darn · light |  | 7 | 5h<br>1h | testkit, landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | darn · light | T11 | 5 | 21h<br>5h | dobby |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Read the Septim gate farm study and decide each mode** | [`septim-farm-followup`](design-septim-farm-followup.md) | 18h<br>18h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Bugs (3)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | 1h<br>1h | dobby, tender, batten |
| B2 |  | **lym loom decision add returns before any push** | [`decision-add-no-push-wait`](design-decision-add-no-push-wait.md) | 1h<br>58m | loom, board, fabric |
| B3 |  | **Test runs write hundreds of dash core dumps a day** | [`tests-dump-core-files`](design-tests-dump-core-files.md) | 19m<br>19m | gate, testkit |

## Enhancements (13)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **The board README shows a queue number only on a task that can start** | [`readme-queue-number-ready-only`](design-readme-queue-number-ready-only.md) |  | 1h<br>1h | board |
| E2 |  | **Gate run logs under Bolt are kept forever** | [`gate-runs-retention`](design-gate-runs-retention.md) |  | 1h<br>1h | gate, cleanup |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) |  | 14h<br>25m | weaver |
| E4 |  | **The Go build cache grows by about 130 GB a day under the gates** | [`go-build-cache-bound`](design-go-build-cache-bound.md) |  | 1h<br>1h | gate, cleanup |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 1d<br>20h | weaver, shed |
| E6 |  | **A Weaver batch reads only its own slice of the plan and record** | [`weaver-batch-reads-own-slice`](design-weaver-batch-reads-own-slice.md) |  | 42m<br>42m | weaver, stencil |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | T38 | 14h<br>14h | dobby, config, orch, heddle |
| E8 |  | **Weaver default ladder starts at sonnet medium, no Haiku** | [`weaver-ladder-sonnet-first`](design-weaver-ladder-sonnet-first.md) |  | 42m<br>40m | weaver |
| E9 |  | **Weaver batches cards by shared files across the card DAG, not only in a row** | [`weaver-dag-batching`](design-weaver-dag-batching.md) |  | 38m<br>38m | weaver |
| E10 |  | **A Weaver batch passes on what it found in the code, so the next one reads less again** | [`weaver-journal-carries-reads`](design-weaver-journal-carries-reads.md) |  | 38m<br>38m | weaver, stencil |
| E11 |  | **A Weaver batch tests only the packages its cards change** | [`weaver-batch-tests-own-packages`](design-weaver-batch-tests-own-packages.md) |  | 38m<br>38m | weaver, gate |
| E12 |  | **Gate test runs at low CPU priority so the desktop stays responsive** | [`gate-runs-at-low-priority`](design-gate-runs-at-low-priority.md) |  | 19m<br>19m | gate, process |
| E13 |  | **The Bolt README shows the settings an operator acts on, per beam** | [`bolt-readme-settings-section`](design-bolt-readme-settings-section.md) |  | 17m<br>17m | board, config |

## Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | T38 | 1d<br>1d | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 1d<br>25m | shed, weaver |
| F5 |  | **Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) |  | 20h<br>5m | gate, process, hibernate, slack |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T10 | **Study: which hub and beam settings the Bolt README should show** | [`bolt-readme-settings-study`](design-bolt-readme-settings-study.md) | 1h<br>1h | board, config |
