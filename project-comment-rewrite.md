# P2 Rewrite the comments and docs of the repository, two runs at a time

Rendered 2026-12-24 23:14 UTC; every age below is as of then.
Under: [Board](README.md).

[`comment-rewrite`](design-comment-rewrite.md) · Age 8h · Owner `neve`

Six comment parts and two doc parts; one run at a time on each account

## Aim

Every comment, docstring and doc file of the repository follows the writing rules of its skills.
`repo-rewrite-scribe` holds the table of what is rewritten.

## Operator decision (2026-12-24)

One run of this project goes at a time on each Claude account, so two in all.
lym has no limit per project, so the parts wait on each other in two chains, one per account:

- account B: `rewrite-part-1`, then `rewrite-part-4`, `rewrite-part-5` and `rewrite-docs-2`;
- account A: `rewrite-part-2`, then `rewrite-part-3`, `rewrite-part-7` and `repo-rewrite-scribe`.

The operator had the last four parts merged into two about equal ones, so parts 6 and 8 no longer exist:
`rewrite-part-5` holds the paths of parts 5 and 6, and `rewrite-part-7` those of parts 7 and 8.
The doc round is split in two the same way. All are released, and each starts by itself when the part before it has landed.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Rewrite the doc files outside docs/overview.md**<br>• Every doc file but the overview on Sonnet in one shot, on account B after rewrite-part-5<br>• `beam: land_notice on` | [`rewrite-docs-2`](design-rewrite-docs-2.md) | sampler | landing · Finalize | neve | `B [2]` | 45m<br>27m | docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Rewrite docs/overview.md and the comments of the last four packages**<br>• The overview and four packages on Sonnet in one shot, on account A after rewrite-part-7<br>• `beam: land_notice on` | [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md) | sampler | T1 |  |  | 9h<br>6m | docs |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Check the doc claims the code contradicts, and correct the docs**<br>• About 200 claims the doc rewrite reported, checked against the code; the old logging inventory goes | [`docs-claims-check`](design-docs-claims-check.md) | darn · light | T3 |  |  | 1m<br>1m | docs |
