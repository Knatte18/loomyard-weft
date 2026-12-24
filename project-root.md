# P0 Root: entries under no project

Rendered 2026-12-24 22:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send to Slack only what needs the operator and can be answered in text**<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) | darn · solid | Darn-Write | neve | `A [1]` | 12h<br>15m | slack, dobby, orch, stencil |
| T2 | **Rewrite the comments of the repository, part 3: shuttle and reed**<br>• Every comment on Sonnet, each changed one read against the code; part 3 of 8<br>• `sampler: code_review false` | [`rewrite-part-3`](design-rewrite-part-3.md) | sampler | landing · Finalize | neve | `A [1]` | 7h<br>7h |  |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Rename the autonomy levels to off and on in code and config, with full auto for on while away**<br>• halts becomes off and full becomes on everywhere, stored config is moved over, and full auto means on while the operator is away | [`auto-mode-names`](design-auto-mode-names.md) | darn · solid | T7<br>T5 |  |  | 7m<br>0m | heddle, orch |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Let a project cap how many of its tasks run at once**<br>• beam.max_runs counts a whole worktree; a heavy project needs a lower limit of its own | [`project-max-runs`](design-project-max-runs.md) |  | 7h<br>7h | board, dobby |
