# Weaver runs one card per batch on Haiku

`weaver-batch-profile` · Note · enhancement, weaver, webster, config

## Seen

The batchifier is its own swappable part, chosen by the `active` key of `batcher.yaml`.
Weaver and Webster read that one key: `internal/loomshed` resolves `batcher.Active` for either implementer, and the template's active profile is `wide`.
Any layer may set `active`, a task's worktree layer included, so one Weaver task can take `identity` today; no key chooses a profile for Weaver alone.
The `wide` estimator models a Webster fork: a start of the Merriam base plus `orientation` (31.4k) plus `batch_growth` (7k) per earlier batch, with a 300k budget and up to 6 cards.
The bench of 2026-11-28 (`docs/research/weaver/bench-2026-11-28/report.md`, plan 1) shows Weaver's batch sessions start at 15k and grow to 401k in batch 1, past the budget the estimator meant to hold.
Webster's forks start at 102k to 112k, so few large batches pay off there; a Weaver session pays no inherited start, and each call re-reads the whole session, so its cost grows with batch length.

## Idea

Weaver runs one card per batch on Haiku (operator, 2026-11-28), which needs no estimator to tune:

- a Weaver key naming its own batch profile, set to the shipped `identity` batchifier, while Webster keeps `active`;
- `weaver.ladder` led by Haiku, with Sonnet and Opus as the rungs a failed attempt climbs to.

A detailed plan card keeps a one-card session small, where Haiku is cheap.
Each batch runs its own card gate, so one card per batch means a gate run per card; the measurement counts them.

Measure it on the bench's plan 1 against the run already recorded, with `active: identity` and the Haiku ladder set in the bench's worktree layer: wall time, dollars, review findings, ladder climbs and gate runs.
