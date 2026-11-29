# Weaver batches cards by shared files across the card DAG, not only in a row

`weaver-dag-batching` · Note · enhancement, weaver

## Seen

`internal/batcher` has two batchifiers: `identity`, one card per batch, and `cost`,
which splits the card sequence into the fewest contiguous batches whose estimated peak context fits a budget.
Weaver runs `identity`, chosen for Haiku's 100k line (`docs/research/weaver-bench-revised.md`).
On `sonnet[medium]` one card per batch cost 24% more than Webster and 17% more than three-card batches,
since every batch pays its cold start, its plan and record reads and its code reads again.

## Idea (operator, 2026-11-29)

Weaver runs on Sonnet, which has no 100k limit, so batches hold several cards.
Batching is smart: a batch may hold cards that are not next to each other in the plan, as long as it breaks no edge of the card DAG.
Cards that touch the same files or packages go together, so the batch reads that code once.
A card joins a batch only when every card it depends on is in an earlier batch or in the same one, ordered before it there.
A context budget per batch still bounds it, around 200k on Sonnet, from the same estimate `cost` uses.
