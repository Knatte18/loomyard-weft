# Merge the hub config layer and P0's config into one

`drop-hub-max-runs` · Task · enhancement, dobby, config, reconcile · running · Code-Burler-Review

## The problem

The hub layer, the per-module files in Bolt's `_lym/config/`, and P0's own config in the prime's weft are two places that both read as hub-wide.
That is redundant and confuses the prime orch.
The config chain that resolves a worktree up through its parents stays as it is.

## Decision (operator, 2026-12-10)

Bolt is P0: the prime's weft config moves into Bolt's `_lym/config/`, and the chain ends there.
Every machine has Bolt.

Rejected: P0's weft holding the config with lym mirroring it to Bolt; keeping both stores and showing them as one layer;
and a full copy per beam with no inheritance.
