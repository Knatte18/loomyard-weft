# Webster batches by dependency and shared code, not only adjacent cards

Webster's default batch profile, `wide`, used the `cost` batchifier.
That batchifier forms contiguous batches only: two cards could share a fork only if they stood next to each other in the plan.
The `wide` profile now uses the `dag` batchifier.
A batch may now hold cards that are not adjacent in the plan, wherever no dependency forbids it,
and it fills up with the cards that share the most files and directories with it.

## What changed

- `internal/batcher/template.yaml`: `profiles.wide.batchifier` is `dag`.
  The profile keeps its `budget` and every `weights` coefficient.
  The `dag` batchifier already prices each batch at its own position with the profile's `orientation` and `batch_growth`,
  so a Webster fork is still priced as inheriting the orchestrating session's context, which grows with each finished batch.
  The `cautious` profile stays on `cost`, for a repository that wants contiguous batches.
- `internal/websterengine/rebaseline.go`: rebaseline rebuilt the batches up to the last begun one by slicing the plan's cards in order.
  So it refused any kept batch whose cards were not adjacent in the plan.
  It now looks up each recorded card id in the plan, and regroups every card outside the kept batches, in plan order.
  Plan card numbers run consecutively, so a card inserted, removed or moved at or before a kept card still changes that card's id and is refused.
  Every other Webster path already maps the recorded partition by card id.
  Batch numbers stay unique and increasing,
  because the `dag` batchifier opens each batch with the lowest unplaced card.
- Docs: the batcher and websterengine package docs, the `rebaseline` help text and `docs/overview.md` describe the new default.

## Design decisions

- No new batchifier kind.
  `dagBatcher` already prices a batch at `before + k` with the profile's start terms.
  A profile that pairs `dag` with the position-growing coefficients is the batchifier the change asks for.
- The `wide` profile keeps its own coefficients, not the `dag` profile's.
  Those are fitted to cold sessions, whose start does not grow with position.
  Under them every batch of the measured plan came out over budget,
  which says nothing about a fork that inherits a session.
- The existing profile name is switched rather than a new profile added, so an operator who chose `wide` gets the new grouping too.
  `webster.batch_profile` keeps its value.
- Only new runs change.
  A run records its partition at first init and never regroups it, so a run already in flight keeps its contiguous batches.

## Tests

- `TestRebaseline_CardSet` gains a row with a begun batch of cards 1 and 3.
  Rebaseline keeps that batch as recorded and regroups only card 2.
  The old slicing refused this plan.
- That test's inserted-card and reordered-card rows used out-of-order card numbers, which the plan parser rejects.
  They now use consecutively numbered plans and still refuse.

## Merge danger

**Door:** two-way
**Blast radius:** webster
