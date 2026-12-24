# Rewrite the comments and docs of the repository, two runs at a time

`comment-rewrite` · Project · enhancement, docs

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
