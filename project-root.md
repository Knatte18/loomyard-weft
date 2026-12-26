# P0 Root: entries under no project

Rendered 2026-12-26 09:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shorten the pattern background files and rewrite them to the scribe rules**<br>• Keep rule, reason, exceptions and enforcing test; cut the rest, and cap the size of a background file | [`pattern-shorten`](design-pattern-shorten.md) | darn · solid | Darn-Write | neve | `A [1]` | 8m<br>8m | pattern, docs |
| T13 | **Study energy-state-analyzer for ideas lym or scribe can use**<br>• Read the open source code quality analyzer for agents, and say what is worth taking over, and what is not | [`energy-analyzer-study`](design-energy-analyzer-study.md) | darn · research | landing · Finalize | neve | `A [1]` | 6m<br>6m | dotnet, gate |
| T14 | **Study how the creator of Claude Code works today for ideas lym can use**<br>• Read the article on Boris Cherny, compare his way of working with what lym does, and say what is worth taking over | [`cherny-workflow-study`](design-cherny-workflow-study.md) | darn · research | landing · Finalize | neve | `A [1]` | 6m<br>6m | claude, orch |

## Operator steps (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  |  | 2d<br>22h | farm |
| U5 |  | **Go through the energy-state-analyzer study and choose what to take over**<br>• Read the findings with the orch, and say yes or no to each idea | [`energy-analyzer-followup`](design-energy-analyzer-followup.md) | T13 |  | 5m<br>5m | dotnet, gate |
| U6 |  | **Go through the study of Boris Cherny's way of working and choose what to take over**<br>• Read the findings with the orch, and say yes or no to each idea | [`cherny-workflow-followup`](design-cherny-workflow-followup.md) | T14 |  | 5m<br>5m | claude, orch |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |

## Features (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide which ideas from the energy-state-analyzer study to take over**<br>• Six ideas for lym, scribe and C# repositories, two of them only lines in a skill or a lens | [`energy-analyzer-study-decisions`](design-energy-analyzer-study-decisions.md) | T13 |  | 1m<br>1m | dotnet, lint |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 13h<br>13h | testkit |
| F3 |  | **Decide what to take over from the study of Boris Cherny's way of working**<br>• Five habits need a yes or no: a flaky-test job, a verify recipe, a threat model page, monthly checks and a shorter writer prompt | [`cherny-workflow-study-decisions`](design-cherny-workflow-study-decisions.md) | T14 |  | 0m<br>0m | claude, orch |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 13h<br>13h | gate, config, farm |
