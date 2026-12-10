# Merge the hub config layer and P0's config into one

`drop-hub-max-runs` · Task · enhancement, dobby, config, reconcile · draft

Depends on: [`root-driven-beam`](design-root-driven-beam.md)

## Open question (operator, 2026-12-10)

The hub layer, the per-module files in Bolt's `_lym/config/`, and P0's own config in the prime's weft are two places that both read as hub-wide.
That is redundant and confuses the prime orch.
The config chain that resolves a worktree up through its parents stays as it is.

Options weighed:

1. Bolt is P0: the prime's weft config moves into Bolt's `_lym/config/`, and the chain ends there.
   Every machine has Bolt. The operator leans to this one.
2. P0's weft holds the config and lym mirrors it to Bolt for other machines.
3. Keep both stores, and show and write them as one layer in the prime.

Rejected: a full copy per beam with no inheritance.

The operator decides before this task is released.
