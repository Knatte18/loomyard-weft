# P0 Root: entries under no project

Rendered 2026-11-29 06:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _on_ (hub-wide) · PR setting _off_ (hub-wide)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Weaver and Webster each name their batch profile in their own config, and Weaver runs one card per batch on Haiku**<br>• The batch profile choice moves from batcher.yaml active to weaver.yaml and webster.yaml; Weaver takes identity on a Haiku-led ladder | [`weaver-batch-profile`](design-weaver-batch-profile.md) | darn · light | landing · Finalize | neve | 10h<br>9h | weaver, webster, config |
| T5 | **lym loom resume and lym loom start wait for the driver to park, with a no-wait option batten passes** | [`loom-verbs-await-park-task`](design-loom-verbs-await-park-task.md) | darn · light | Darn-Write | neve | 11h<br>8h | loom, batten |
| T6 | **The driver gives each stop an identity, counts halts at a row with lym retries, and records a halt four facts** | [`stop-halt-count-task`](design-stop-halt-count-task.md) | darn · light | Darn-Write | neve | 11h<br>8h | shed, loom |
| T30 | **PR-Review session tests drive pullrequest.Client over a recorded GitHub stand-in instead of prkit.API** | [`pr-review-github-recorded`](design-pr-review-github-recorded.md) | darn · light | Code-Burler-Fix | neve | 19h<br>14h | testkit, landing |

## Ready (1)

| # | Task | Slug | Recipe | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| T8 | **Tier guard violations from a Webster batch surface only at the landing gate** | [`source-guards-in-batch-gate`](design-source-guards-in-batch-gate.md) | darn · light |  | 8h<br>8h | gate, webster |

## Layer A (1)

| # | Task | Slug | Recipe | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| T4 | **Bench the revised Weaver, one card per batch on Haiku, against Webster**<br>• A new bench once Weaver names its own batch profile and runs one card per batch on a Haiku-led ladder | [`weaver-bench-revised`](design-weaver-bench-revised.md) | darn · docs | T3 | 10h<br>8h | weaver, webster |

## Research (2)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| R1 |  | **Read the Septim gate farm study and decide each mode** | [`septim-farm-followup`](design-septim-farm-followup.md) | 12h<br>12h | gate |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) | 11d<br>11d | shuttle |

## Bugs (6)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| B1 |  | **Test git runs allow only the file protocol, widened per command for ext and loopback tests** | [`git-protocol-file-only`](design-git-protocol-file-only.md) | 12h<br>11h | testkit, git |
| B2 |  | **Finalize and batch gates take no inert-history carry from another tree** | [`inert-carry-exact-at-finalize`](design-inert-carry-exact-at-finalize.md) | 8h<br>8h | gate |
| B3 |  | **Code review fix on the change description can be invalid: review and fix stencils name neither its format nor validate-description** | [`review-fix-description-format`](design-review-fix-description-format.md) | 8h<br>8h | burler, stencil, loom |
| B4 |  | **lym loom validate-plan runs for minutes under load and prints nothing meanwhile** | [`validate-plan-slow-silent`](design-validate-plan-slow-silent.md) | 8h<br>8h | loom |
| B5 |  | **Dobby posts a refused beam.autonomy on its own tick** | [`autonomy-refusal-own-tick`](design-autonomy-refusal-own-tick.md) | 14h<br>14h | dobby |
| B6 |  | **Resumed webster Master cannot read earlier batches' digests, so summary.md omits deviations** | [`resumed-master-reads-digests`](design-resumed-master-reads-digests.md) | 8h<br>8h | webster |

## Enhancements (7)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **machinecli start tests drive the real kwinplace.Spawn through a recording wrapper** | [`machinecli-real-kwinplace-test`](design-machinecli-real-kwinplace-test.md) |  | 12h<br>12h | testkit, termwindow |
| E2 |  | **A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats** | [`recorded-llm-session-standin`](design-recorded-llm-session-standin.md) |  | 12h<br>12h | testkit |
| E3 |  | **Weaver runs independent one-card batches in parallel, each in its own worktree** | [`weaver-parallel-cards`](design-weaver-parallel-cards.md) | T4 | 8h<br>8h | weaver |
| E4 |  | **Drive the Record-Seed Stuck recoveries through loom resume in a tier-2 test** | [`record-seed-stuck-resume-test`](design-record-seed-stuck-resume-test.md) |  | 10h<br>10h | loom |
| E5 | L | **Weaver runs each batch as a Shed row of the new kind and drops its own stop, re-entry, resume and lock code** | [`weaver-onto-shed-rows`](design-weaver-onto-shed-rows.md) | F4 | 18h<br>14h | weaver, shed |
| E6 |  | **Run watch sends one line per normal landing, not two** | [`run-watch-quiet-landings`](design-run-watch-quiet-landings.md) |  | 8h<br>8h | dobby |
| E7 |  | **The unattended autonomy level is renamed full, and the glossary admits auto and full auto** | [`autonomy-level-full`](design-autonomy-level-full.md) | T38 | 8h<br>8h | dobby, config, orch, heddle |

## Features (3)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator** | [`autonomy-intake-runs`](design-autonomy-intake-runs.md) | T38 | 1d<br>19h | board, orch, dobby |
| F4 | L | **Shed gains a row that repeats or unfolds into rows from a list, so a producer such as Weaver runs one step per batch** | [`shed-dynamic-rows`](design-shed-dynamic-rows.md) |  | 18h<br>14h | shed, weaver |
| F5 |  | **Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2** | [`remote-gate-farm`](design-remote-gate-farm.md) |  | 14h<br>14h | gate, process, hibernate |
