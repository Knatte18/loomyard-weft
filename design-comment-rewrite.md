# Rewrite the comments and docs of the repository, two runs at a time

`comment-rewrite` · Project · enhancement, docs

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
