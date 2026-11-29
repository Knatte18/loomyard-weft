# P0 Root: entries under no project

Rendered 2026-11-29 11:02 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A recovered stuck batch keeps the first attempt renames in its persisted digest** | [`recovered-digest-keeps-renames`](design-recovered-digest-keeps-renames.md) | darn · light | landing · Finalize | neve | 2h<br>56m | webster |
| T4 | **Bench the revised Weaver, one card per batch on Haiku, against Webster**<br>• A new bench once Weaver names its own batch profile and runs one card per batch on a Haiku-led ladder | [`weaver-bench-revised`](design-weaver-bench-revised.md) | darn · docs | Darn-Write | neve | 15h<br>13h | weaver, webster |

## Ready (8)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A placement child under next never settles its window, which stays where KWin opened it** | [`place-window-child-never-settles`](design-place-window-child-never-settles.md) | darn · light |  | 1 | 44m<br>42m | termwindow, desktop |
| T6 | **Remote teardown tests: a true doc comment and a pinned transport error chain** | [`remote-teardown-test-gaps`](design-remote-teardown-test-gaps.md) | darn · light |  | 9 | 2h<br>54m | fabric, testkit |
| T8 | **machinecli start tests drive the real kwinplace.Spawn through a recording wrapper** | [`machinecli-real-kwinplace-test`](design-machinecli-real-kwinplace-test.md) | darn · light |  | 10 | 17h<br>54m | testkit, termwindow |
| T9 | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) | motif |  | 11 | 17h<br>54m | testkit |
| T10 | **Study: which hub and beam settings the Bolt README should show** | [`bolt-readme-settings-study`](design-bolt-readme-settings-study.md) | darn · docs |  | 12 | 47m<br>47m | board, config |
| T12 | **Bring the repository README up to date** | [`readme-refresh-module-layers`](design-readme-refresh-module-layers.md) | darn · docs |  | 13 | 47m<br>39m | docs |
| T13 | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) | darn · light |  | 14 | 4h<br>28m | testkit, landing |
| T19 | **Measure gate tier1 and tier2 on Septim against Neve** | [`septim-gate-measure`](design-septim-gate-measure.md) | darn · docs |  | 15 | 0m<br>0m | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Run watch sends one line per normal landing, not two** | [`run-watch-quiet-landings`](design-run-watch-quiet-landings.md) | darn · light | T32 | 8 | 13h<br>4h | dobby |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | darn · light | T11 | 7 | 19h<br>4h | dobby |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Read the Septim gate farm study and decide each mode** | [`septim-farm-followup`](design-septim-farm-followup.md) | 17h<br>17h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Bugs (1)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Pause lift resumes only stops the pause caused** | [`pause-lift-own-stops-only`](design-pause-lift-own-stops-only.md) | T32 | 3m<br>3m | dobby, tender, batten |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **The board README shows a queue number only on a task that can start** | [`readme-queue-number-ready-only`](design-readme-queue-number-ready-only.md) |  | 40m<br>40m | board |
| E2 |  | **Gate run logs under Bolt are kept forever** | [`gate-runs-retention`](design-gate-runs-retention.md) |  | 12m<br>12m | gate, cleanup |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) | T4 | 13h<br>13h | weaver |
| E4 |  | **The Go build cache grows by about 130 GB a day under the gates** | [`go-build-cache-bound`](design-go-build-cache-bound.md) |  | 12m<br>12m | gate, cleanup |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 23h<br>19h | weaver, shed |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | T38 | 13h<br>13h | dobby, config, orch, heddle |

## Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | T38 | 1d<br>1d | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 23h<br>19h | shed, weaver |
| F5 |  | **Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) |  | 19h<br>19h | gate, process, hibernate |
