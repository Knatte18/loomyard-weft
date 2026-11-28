# Weaver and Webster each name their batch profile in their own config, and Weaver runs one card per batch on Haiku

`weaver-batch-profile` · Task · enhancement, weaver, webster, config · running · Code-Burler-Review

## Seen

The batchifier is its own swappable part, chosen today by the `active` key of `batcher.yaml`.
Weaver and Webster read that one key: `internal/loomshed` resolves `batcher.Active` for either implementer, and the template's active profile is `wide`.
The `wide` estimator models a Webster fork: a start of the Merriam base plus `orientation` (31.4k) plus `batch_growth` (7k) per earlier batch, with a 300k budget and up to 6 cards.
The bench of 2026-11-28 (`docs/research/weaver/bench-2026-11-28/report.md`, plan 1) shows Weaver's batch sessions start at 15k and grow to 401k in batch 1, past the budget the estimator meant to hold.
Webster's forks start at 102k to 112k, so few large batches pay off there; a Weaver session pays no inherited start, and each call re-reads the whole session, so its cost grows with batch length.

## Decision (operator, 2026-11-28)

Which batch profile an implementer uses is that implementer's config, not the batchifier's:

- `weaver.yaml` and `webster.yaml` each gain a key naming a profile under `batcher.yaml`'s `profiles`;
- `batcher.yaml` keeps only the profiles, and its `active` key is retired, with the usual retired-key refusal and reconcile;
- Webster's template names `wide`, Weaver's names `identity`, one card per batch, which needs no estimator to tune.

## Idea

Weaver runs its one-card batches on Haiku (operator, 2026-11-28): `weaver.ladder` led by Haiku, with Sonnet and Opus as the rungs a failed attempt climbs to.
A detailed plan card keeps a one-card session small, where Haiku is cheap.
The bench that measures it is an entry of its own, which waits for this one.
