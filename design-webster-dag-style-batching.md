# Webster batches by dependency and shared code, not only adjacent cards

`webster-dag-style-batching` · Task · enhancement, webster · draft

Depends on: [`implement-row-name`](design-implement-row-name.md), [`budget-only-verdict-sites`](design-budget-only-verdict-sites.md)

## Seen

Webster's `wide` profile uses the `cost` batchifier, which forms only contiguous batches: it can join cards that stand next to each other in the plan, nothing else.
Weaver's `dag` batchifier (`internal/batcher/dag.go`) takes cards out of plan order when no dependency forbids it,
and fills a batch with the cards that share the most files and directories with it.
In the bench of 2026-11-30 (`docs/research/weaver-tuning-bench.md`) that cut nine batches to four.
That count was made with the `dag` weights of the time.
`05c5135c2` has since refitted them to the bench run's measured peaks, and under the new weights all four batches are over budget,
so the batcher would split each (`docs/research/weaver/dag-estimate-calibration-2026-11-30.md`).
One run with the new weights is measured, on another plan (`710f6612d`, `docs/research/weaver-bench-quality-review.md`):
nine cards made six batches, where the old weights make four by computation,
and three of the six still peaked over the 200k budget, at 308k to 446k against estimates of 181k to 209k.

## Operator view (2026-11-30)

Contiguous-only batching is too restrictive; Webster should batch more the way `dag` does.

## Idea

Give Webster a batchifier that groups by the `dag` dependency graph and shared code,
while keeping the `cost` estimator's position terms (`orientation`, `batch_growth`),
since a Webster fork inherits Merriam's start and its context grows with its position.
