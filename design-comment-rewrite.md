# Rewrite the comments and docs of the repository, two runs at a time

`comment-rewrite` · Project · enhancement, docs

## Aim

Every comment, docstring and doc file of the repository follows the writing rules of its skills.
`repo-rewrite-scribe` holds the table of what is rewritten.

## Operator decision (2026-12-24)

At most two runs of this project go at once.
lym has no limit per project, so the parts wait on each other in two chains:

- `rewrite-part-1`, then `rewrite-part-4`, `rewrite-part-6` and `rewrite-part-8`;
- `rewrite-part-2`, then `rewrite-part-3`, `rewrite-part-5` and `rewrite-part-7`.

`rewrite-part-3` and `rewrite-part-4` had already started, so a hold keeps them still until the part before them has landed.
Parts 5 to 8 are parked by the operator, and only the operator's word lifts that.
