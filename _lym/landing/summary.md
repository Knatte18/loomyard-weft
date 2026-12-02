# Webster batches by dependency and shared code, not only adjacent cards

Webster's `wide` profile now uses the `dag` batchifier instead of `cost`.
`cost` joins only cards that stand next to each other in the plan.
`dag` takes cards out of plan order when no dependency forbids it, and fills a batch with the cards that share the most files and directories.

The `wide` profile keeps its own estimator coefficients, including the position terms `orientation` and `batch_growth`.
A webster fork inherits Merriam's start, and that context grows with each finished batch, so each batch is priced at its position.
The `dag` batchifier already prices each batch at its position in the run (`position := before + len(batches) + 1` in `internal/batcher/dag.go`), so no batchifier code changes.
Only the `NewDAG` doc comment changes: it said every batch was a cold session.
The `dag` profile keeps its cold-session coefficients, and `cautious` stays on `cost`.

## Rebaseline

A rebaseline used to keep the leading batches by slicing the plan, which assumed a kept batch holds adjacent cards.
A `dag` batch may not, so `rebaselineBatches` in `internal/websterengine` now:

- takes each kept batch's cards from the plan by id, and batches every other card in plan order;
- refuses with `ErrRebaselineCardSetChanged` when a recorded card id is no longer in the plan;
- refuses the same way when a card of a kept batch now depends on a card outside every kept batch, since that card would run after it.

Plan card numbers run consecutively, so a card inserted, removed or moved at or before a kept card changes its id and is refused as before.
The `lym webster rebaseline` help text, the `websterengine` package doc and the `Rebaseline` doc say "outside the kept batches" where they said "after the last begun batch".

## Docs and tests

- `internal/batcher/template.yaml` and the `internal/batcher` package doc describe `wide` as a `dag` profile and `cautious` as the contiguous `cost` profile.
- `contracts/specs/implementer-spec.md`, `docs/overview.md` and `tools/sandbox/SANDBOX-WEBSTER-SUITE.md` no longer call `wide` a cost profile.
- `TestProfileWeights` pins `wide` to `dag` and `cautious` to `cost`, with equal `max_cards`.
- `TestRebaseline_CardSet` gains a row where a kept batch holds cards apart in the plan and a row where a kept card depends on a tail card.
  Two existing rows renumber their cards, since ids now come from the plan.

## To check by hand

- The `wide` profile under `dag` is unmeasured; its weights and budget are unchanged by this diff.
  The only measurement is of the `dag` profile's own refitted weights, in `docs/research/weaver-bench-quality-review.md` (plan `710f6612d`):
  three of six batches peaked over the 200k budget, at 308k to 446k against estimates of 181k to 209k.
  Check that `wide`'s 300000 budget holds on a real webster run.
- The `implementer-spec.md` text on `wide` and `dag` is reworded to say both are dependency-graph profiles; confirm it reads right.
- A rebaseline that keeps a batch whose card depends on a tail card is refused with a fresh-restart way forward; confirm that is the wanted outcome rather than regrouping the tail.

## Merge danger

**Door:** two-way
**Blast radius:** webster
