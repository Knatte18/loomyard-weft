# P0 Root: entries under no project

Rendered 2026-12-24 14:10 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Second rewrite pilot: four packages, parallel leads, and large files on Sonnet**<br>• Rewrite the comments of four packages with several leads at once before the whole repository is released<br>• `sampler: code_review false` | [`rewrite-pilot-2`](design-rewrite-pilot-2.md) | sampler | landing · Finalize | neve | `B [2]` | 1h<br>1h |  |
| T3 | **Refusals still tell a session to run a git push the shell guard refuses**<br>• Name a lym verb, or the orch or operator, where a way forward names a raw git push an agent cannot run | [`raw-push-way-forward`](design-raw-push-way-forward.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 5h<br>5h | fabric, batten, landing |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Rewrite the comments of eight packages, the first part of the repository**<br>• Gate, board, creel, Slack, report and drift packages; every changed comment is read against the code<br>• `sampler: code_review false` | [`rewrite-part-1`](design-rewrite-part-1.md) | sampler |  | 1 |  | 0m<br>0m |  |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **A rewrite commits broken layout, and its leads copy every prompt out**<br>• lym rewrite check compares tokens only, so gofmt had to repair 7 files; shorter prompts would cut the leads cost | [`rewrite-check-layout`](design-rewrite-check-layout.md) | darn · solid | T8 |  |  | 11m<br>0m | tools |
| T6 | `draft` **Check the comments the second rewrite pilot found the code may contradict**<br>• About 50 comments in four packages, most unverified; correct the false ones | [`pilot-comment-contradictions`](design-pilot-comment-contradictions.md) | darn · light | T1<br>T8 |  |  | 11m<br>0m | weaver, desktop, parsers, fsutil |
| T7 | `draft` **Rewrite the repository's comments and docs**<br>• Rewrite docstrings, comments and doc files with the operator, by many agents<br>• `sampler: code_review false` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T8<br>T4<br>T5<br>T6<br>T3 |  |  | 3m<br>0m | docs |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 23h<br>20h | farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>19h | codex, shuttle |
| E4 |  | `parked` **Send to Slack only what needs the operator and can be answered in text**<br>• **Parked**: the operator asked to park it (operator, 2026-12-24)<br>• Third halts, stalls and splits go to the orch, steps at the machine stay on the board, and away survives Remote Control | [`slack-only-answerable`](design-slack-only-answerable.md) |  | 4h<br>2h | slack, dobby, orch, stencil |
