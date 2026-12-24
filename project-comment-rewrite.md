# P2 Rewrite the comments and docs of the repository, two runs at a time

Rendered 2026-12-24 22:28 UTC; every age below is as of then.
Under: [Board](README.md).

[`comment-rewrite`](design-comment-rewrite.md) · Age 7h · Owner `neve`

Six parts for the source comments, then the doc files; one run at a time on each account

## Aim

Every comment, docstring and doc file of the repository follows the writing rules of its skills.
`repo-rewrite-scribe` holds the table of what is rewritten.

## Operator decision (2026-12-24)

One run of this project goes at a time on each Claude account, so two in all.
lym has no limit per project, so the parts wait on each other in two chains, one per account:

- account B: `rewrite-part-1`, then `rewrite-part-4` and `rewrite-part-5`;
- account A: `rewrite-part-2`, then `rewrite-part-3` and `rewrite-part-7`.

The operator had the last four parts merged into two about equal ones, so parts 6 and 8 no longer exist:
`rewrite-part-5` holds the paths of parts 5 and 6, and `rewrite-part-7` those of parts 7 and 8.
Both are released, and each starts by itself when the part before it has landed.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Rewrite the comments of the repository: plans, gate slots, git, the orch and internal packages a to l**<br>• Every comment on Sonnet in one shot, with no reader or reviewer afterwards<br>• `beam: land_notice on` | [`rewrite-part-5`](design-rewrite-part-5.md) | sampler | Sampler-Session | neve | `B [2]` | 7h<br>11m |  |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Rewrite the comments of the repository: internal packages l to z, lymnet, commands and tools**<br>• Every comment on Sonnet in one shot, with no reader or reviewer afterwards<br>• `beam: land_notice on` | [`rewrite-part-7`](design-rewrite-part-7.md) | sampler | T2 |  |  | 7h<br>11m |  |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Rewrite the doc files, the last part of the repository rewrite**<br>• The doc round, and two small packages the parts leave out; its body holds the table of what is rewritten<br>• `beam: land_notice on` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T2<br>T9<br>T11<br>T1 |  |  | 8h<br>11m | docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Rewrite the doc files, second half: PATTERN, sandbox suites and reference**<br>• Every doc file on Sonnet in one shot, on account B after rewrite-part-5<br>• `beam: land_notice on` | [`rewrite-docs-2`](design-rewrite-docs-2.md) | sampler | T9 |  |  | 0m<br>0m | docs |
