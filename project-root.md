# P0 Root: entries under no project

Rendered 2026-12-24 14:51 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (9)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Rewrite the comments of the repository, part 2: loom, dobby, batten and landing**<br>• Every comment on Sonnet, each changed one read against the code; part 2 of 8<br>• `sampler: code_review false` | [`rewrite-part-2`](design-rewrite-part-2.md) | sampler | Sampler-Session | neve | `B [2]` | 9m<br>8m |  |
| T2 | **Rewrite the comments of the repository, part 3: shuttle and reed**<br>• Every comment on Sonnet, each changed one read against the code; part 3 of 8<br>• `sampler: code_review false` | [`rewrite-part-3`](design-rewrite-part-3.md) | sampler | Sampler-Session | neve | `A [1]` | 9m<br>8m |  |
| T3 | **Rewrite the comments of the repository, part 4: fabric and the sheds**<br>• Every comment on Sonnet, each changed one read against the code; part 4 of 8<br>• `sampler: code_review false` | [`rewrite-part-4`](design-rewrite-part-4.md) | sampler | Sampler-Session | neve | `B [2]` | 8m<br>8m |  |
| T8 | **Rewrite the comments of eight packages, the first part of the repository**<br>• Gate, board, creel, Slack, report and drift packages; every changed comment is read against the code<br>• `sampler: code_review false` | [`rewrite-part-1`](design-rewrite-part-1.md) | sampler | Sampler-Session | neve | `B [2]` | 42m<br>41m |  |
| T9 | `parked` **Rewrite the comments of the repository, part 5: plans, gate slots, git and the orch**<br>• **Parked**: the operator asked to stop and park it (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 5 of 8<br>• `sampler: code_review false` | [`rewrite-part-5`](design-rewrite-part-5.md) | sampler | starting · Seed-Child | neve |  | 8m<br>8m |  |
| T10 | `parked` **Rewrite the comments of the repository, part 6: the other internal packages, a to l**<br>• **Parked**: the operator asked to stop and park it (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 6 of 8<br>• `sampler: code_review false` | [`rewrite-part-6`](design-rewrite-part-6.md) | sampler | Sampler-Session | neve |  | 8m<br>8m |  |
| T11 | `parked` **Rewrite the comments of the repository, part 7: the other internal packages, l to z**<br>• **Parked**: the operator asked to stop and park it (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 7 of 8<br>• `sampler: code_review false` | [`rewrite-part-7`](design-rewrite-part-7.md) | sampler | Sampler-Session | neve | `A [1]` | 8m<br>8m |  |
| T12 | `parked` **Rewrite the comments of the repository, part 8: lymnet, commands and tools**<br>• **Parked**: the operator asked to stop and park it (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 8 of 8<br>• `sampler: code_review false` | [`rewrite-part-8`](design-rewrite-part-8.md) | sampler | Sampler-Session | neve | `A [1]` | 8m<br>8m |  |
| T13 | **Setting a task back to draft answers ok while its run has already started**<br>• The dobby starts a run seconds before the board shows it, and a draft set in that gap is written over | [`draft-after-start`](design-draft-after-start.md) | darn · solid | starting · Open-Window | neve |  | 2m<br>0m | board, dobby, batten |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A rewrite commits broken layout, and its leads copy every prompt out**<br>• The check misses broken layout; leads copy whole prompts out, and the coordinator checks and corrects by itself | [`rewrite-check-layout`](design-rewrite-check-layout.md) | darn · solid | T8 |  |  | 52m<br>21m | tools |
| T6 | **Check the comments the second rewrite pilot found the code may contradict**<br>• About 50 comments in four packages, most unverified; correct the false ones | [`pilot-comment-contradictions`](design-pilot-comment-contradictions.md) | darn · light | T8 |  |  | 52m<br>41m | weaver, desktop, parsers, fsutil |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Rewrite the doc files, the last part of the repository rewrite**<br>• The doc round, and two small packages the parts leave out; its body holds the table of what is rewritten<br>• `sampler: code_review false` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T8<br>T1<br>T2<br>T3<br>T9<br>T10<br>T11<br>T12<br>T5<br>T6 |  |  | 44m<br>7m | docs |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 1d<br>21h | farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>20h | codex, shuttle |
| E4 |  | `parked` **Send to Slack only what needs the operator and can be answered in text**<br>• **Parked**: the operator asked to park it (operator, 2026-12-24)<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) |  | 4h<br>3h | slack, dobby, orch, stencil |
