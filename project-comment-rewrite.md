# P2 Rewrite the comments and docs of the repository, two runs at a time

Rendered 2026-12-24 15:05 UTC; every age below is as of then.
Under: [Board](README.md).

[`comment-rewrite`](design-comment-rewrite.md) · Age 9m · Owner `neve`

Eight parts for the source comments, then the doc files

## Aim

Every comment, docstring and doc file of the repository follows the writing rules of its skills.
`repo-rewrite-scribe` holds the table of what is rewritten.

## Operator decision (2026-12-24)

One run of this project goes at a time on each Claude account, so two in all.
lym has no limit per project, so the parts wait on each other in two chains, one per account:

- account B: `rewrite-part-1`, then `rewrite-part-4`, `rewrite-part-6` and `rewrite-part-8`;
- account A: `rewrite-part-2`, then `rewrite-part-3`, `rewrite-part-5` and `rewrite-part-7`.

`rewrite-part-2` started on account B.
`rewrite-part-3` and `rewrite-part-4` had already started, so the orch's hold keeps them still until the part before them has landed.
Parts 5 to 8 are parked.
The orch lifts the park of one part and releases it when the part before it has landed and its account is free.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **Rewrite the doc files, the last part of the repository rewrite**<br>• The doc round, and two small packages the parts leave out; its body holds the table of what is rewritten<br>• `sampler: code_review false` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T8<br>T1<br>T2<br>T3<br>T9<br>T10<br>T11<br>T12<br>T5<br>T6 |  |  | 58m<br>8m | docs |
| T9 | `draft` `parked` **Rewrite the comments of the repository, part 5: plans, gate slots, git and the orch**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 5 of 8<br>• `beam: land_notice on` | [`rewrite-part-5`](design-rewrite-part-5.md) | sampler | T2 |  |  | 23m<br>0m |  |
| T10 | `draft` `parked` **Rewrite the comments of the repository, part 6: the other internal packages, a to l**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 6 of 8<br>• `beam: land_notice on` | [`rewrite-part-6`](design-rewrite-part-6.md) | sampler | T3 |  |  | 23m<br>9m |  |
| T11 | `draft` `parked` **Rewrite the comments of the repository, part 7: the other internal packages, l to z**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 7 of 8<br>• `beam: land_notice on` | [`rewrite-part-7`](design-rewrite-part-7.md) | sampler | T9 |  |  | 23m<br>9m |  |
| T12 | `draft` `parked` **Rewrite the comments of the repository, part 8: lymnet, commands and tools**<br>• **Parked**: the orch lifts it when the part before it has landed and its account is free (operator, 2026-12-24)<br>• Every comment on Sonnet, each changed one read against the code; part 8 of 8<br>• `beam: land_notice on` | [`rewrite-part-8`](design-rewrite-part-8.md) | sampler | T10 |  |  | 23m<br>8m |  |
