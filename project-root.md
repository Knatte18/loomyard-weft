# P0 Root: entries under no project

Rendered 2026-12-24 22:16 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Send to Slack only what needs the operator and can be answered in text**<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) | darn · solid | starting · Open-Window | neve |  | 12h<br>2m | slack, dobby, orch, stencil |
| T2 | **Rewrite the comments of the repository, part 3: shuttle and reed**<br>• Every comment on Sonnet, each changed one read against the code; part 3 of 8<br>• `sampler: code_review false` | [`rewrite-part-3`](design-rewrite-part-3.md) | sampler | Sampler-Session | neve | `A [1]` | 7h<br>7h |  |
| T3 | **Rewrite the comments of the repository, part 4: fabric and the sheds**<br>• Every comment on Sonnet, each changed one read against the code; part 4 of 8<br>• `sampler: code_review false` | [`rewrite-part-4`](design-rewrite-part-4.md) | sampler | landing · Finalize | neve | `B [2]` | 7h<br>7h |  |
| T5 | **A rewrite commits broken layout, and its leads copy every prompt out**<br>• The check misses broken layout; leads copy whole prompts out, and the coordinator checks and corrects by itself | [`rewrite-check-layout`](design-rewrite-check-layout.md) | darn · solid | landing · Finalize | neve | `A [1]` | 8h<br>7h | tools |
| T13 | **Setting a task back to draft answers ok while its run has already started**<br>• The dobby starts a run seconds before the board shows it, and a draft set in that gap is written over | [`draft-after-start`](design-draft-after-start.md) | darn · solid | landing · Finalize | neve | `A [1]` | 7h<br>7h | board, dobby, batten |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>1d | farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1d | codex, shuttle |
| E2 |  | **Decision for slack-only-answerable: what goes to Slack**<br>• The operator's settled list of what is posted to Slack and what is not | [`slack-decision`](design-slack-decision.md) |  | 0m<br>0m | slack |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Let a project cap how many of its tasks run at once**<br>• beam.max_runs counts a whole worktree; a heavy project needs a lower limit of its own | [`project-max-runs`](design-project-max-runs.md) |  | 7h<br>7h | board, dobby |
