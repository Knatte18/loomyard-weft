# P0 Root: entries under no project

Rendered 2026-11-29 07:13 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Code review fix on the change description can be invalid: review and fix stencils name neither its format nor validate-description** | [`review-fix-description-format`](design-review-fix-description-format.md) | darn · light | starting · Worktree-Create | neve | 9h<br>1h | burler, stencil, loom |
| T4 | **Bench the revised Weaver, one card per batch on Haiku, against Webster**<br>• A new bench once Weaver names its own batch profile and runs one card per batch on a Haiku-led ladder | [`weaver-bench-revised`](design-weaver-bench-revised.md) | darn · docs | Darn-Write | neve | 11h<br>9h | weaver, webster |
| T6 | **The driver gives each stop an identity, counts halts at a row with lym retries, and records a halt four facts** | [`stop-halt-count-task`](design-stop-halt-count-task.md) | darn · light | Code-Burler-Fix | neve | 12h<br>9h | shed, loom |
| T12 | **Drive the Record-Seed Stuck recoveries through loom resume in a tier-2 test** | [`record-seed-stuck-resume-test`](design-record-seed-stuck-resume-test.md) | darn · light | Darn-Write | neve | 11h<br>57m | loom |
| T13 | **Test git runs allow only the file protocol, widened per command for ext and loopback tests** | [`git-protocol-file-only`](design-git-protocol-file-only.md) | darn · light | Code-Burler-Review | neve | 13h<br>57m | testkit, git |

## Ready (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tier guard violations from a Webster batch surface only at the landing gate** | [`source-guards-in-batch-gate`](design-source-guards-in-batch-gate.md) | darn · light |  | 13 | 9h<br>9h | gate, webster |
| T9 | **lym loom validate-plan runs for minutes under load and prints nothing meanwhile** | [`validate-plan-slow-silent`](design-validate-plan-slow-silent.md) | darn · light |  | 11 | 9h<br>1h | loom |
| T10 | **Resumed webster Master cannot read earlier batches' digests, so summary.md omits deviations** | [`resumed-master-reads-digests`](design-resumed-master-reads-digests.md) | darn · light |  | 12 | 9h<br>1h | webster |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize and batch gates take no inert-history carry from another tree** | [`inert-carry-exact-at-finalize`](design-inert-carry-exact-at-finalize.md) | darn · light | T8 | 10 | 9h<br>51m | gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Run watch sends one line per normal landing, not two** | [`run-watch-quiet-landings`](design-run-watch-quiet-landings.md) | darn · light | T32 | 14 | 9h<br>57m | dobby |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | darn · light | T11 | 9 | 16h<br>57m | dobby |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Read the Septim gate farm study and decide each mode** | [`septim-farm-followup`](design-septim-farm-followup.md) | 13h<br>13h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Enhancements (6)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **machinecli start tests drive the real kwinplace.Spawn through a recording wrapper** | [`machinecli-real-kwinplace-test`](design-machinecli-real-kwinplace-test.md) |  | 13h<br>13h | testkit, termwindow |
| E2 |  | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) |  | 13h<br>13h | testkit |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) | T4 | 9h<br>9h | weaver |
| E4 |  | **Record the first ghrec GitHub scenario and move the PR-Review mail test onto it** | [`ghrec-first-recording`](design-ghrec-first-recording.md) |  | 43m<br>43m | testkit, landing |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 19h<br>15h | weaver, shed |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | T38 | 9h<br>9h | dobby, config, orch, heddle |

## Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | T38 | 1d<br>21h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 19h<br>15h | shed, weaver |
| F5 |  | **Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) |  | 15h<br>15h | gate, process, hibernate |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T5 | **lym loom resume and lym loom start wait for the driver to park, with a no-wait option batten passes** | [`loom-verbs-await-park-task`](design-loom-verbs-await-park-task.md) | 12h<br>9h | loom, batten |
