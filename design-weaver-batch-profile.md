# Weaver gets its own batch profile, sized for sessions that start empty

`weaver-batch-profile` · Note · enhancement, weaver, webster, config

## Seen

Weaver and Webster share one batchifier: `internal/loomshed` resolves `batcher.Active` for either implementer, and the template's active profile is `wide`.
That profile's estimator models a Webster fork: a start of the Merriam base plus `orientation` (31.4k) plus `batch_growth` (7k) per earlier batch, with a 300k budget and up to 6 cards.
The bench of 2026-11-28 (`docs/research/weaver/bench-2026-11-28/report.md`, plan 1) shows Weaver's batch sessions start at 15k and grow to 401k in batch 1, past the budget the estimator meant to hold.
Webster's forks start at 102k to 112k, so few large batches pay off there; a Weaver session pays no inherited start, and each call re-reads the whole session, so its cost grows with batch length.

## Idea

Give Weaver its own batch profile, chosen when the Weaver row runs, and run its small batches on Haiku (operator, 2026-11-28):

- an estimator whose start is Weaver's measured session start, with no `orientation` and no `batch_growth`, and whose in-batch coefficients are fitted on Weaver sessions;
- a low budget, about 75k peak, so each batch stays where Haiku is cheap and works well;
- `weaver.ladder` led by Haiku, with Sonnet and Opus as the rungs a failed attempt climbs to.

Each batch runs its own card gate, so more batches mean more gate runs; the profile keeps that cost in view.

Measure it on the bench's plan 1 against the run already recorded: wall time, dollars, review findings and gate runs.
