# Weaver: Sonnet ladder, DAG batching, sliced batch prompts

Weaver's defaults were built around one card per batch on Haiku, so every card paid for a cold start and for reading
the plan, the records and the code again.
This change moves Weaver to Sonnet with several cards per batch, and narrows what each batch reads and tests.

## What changes

- **Ladder.** The shipped ladder is `sonnet[medium]`, then `opus[medium]`.
- **Batching.** Weaver's shipped `batch_profile` is `dag`, a new batchifier in `internal/batcher`.
  It may group cards that are not adjacent in the plan, prefers cards that share files or directories,
  and never runs a card before one it depends on.
  The profile ships with a 200k budget and at most 6 cards; a card over budget runs alone.
- **Prompt.** Go renders into the batch prompt what its cards need:
  each card's text and Card Index entry, the run journal, Shared Decisions, Rename mechanic,
  the index entries of used cards, the cited `D<n>` decisions and every added-after-Discussion entry.
  The strand opens the decision record only on an apparent conflict.
- **Journal reads.** A batch report may list `reads` (path, lines, what the span holds),
  which the journal carries to later batches.
- **Tests per batch.** The batch's gate is one `card` call over all its cards, running their own packages alone.
  Dependent packages, guard tests and main packages are left to the plan-level verify.
- **Verify lines.** The Weaver stencil runs a card's `**Verify:**` line through `lym gate card-verify`.

A hub whose `weaver.yaml` already sets `ladder` or `batch_profile` keeps its own values.

## Design decisions

- **Dependency edges** run only from an earlier card to a later one, so plan order is always a valid order.
  Shared refs include member chains and a file or package ref covering a member.
  A card that deletes or renames anything depends on every earlier card.
  Cards joined by the cover or C# re-sign rules never share a batch.
- **Batch order.** The `Batcher` contract now promises dependency order rather than card order.
  Batch numbers, each its first card's, still ascend but skip cards an earlier batch holds.
- **Begun batches** are not regrouped on re-entry.
  Only the other cards are batched again, and a plan edit that removes a begun card,
  or makes one depend on an unbuilt card outside the batch, is refused.
- **One batch gate entry per attempt.** The per-card entries on the strand's gate spec are gone,
  and the caller's row gates still follow the batch's own entry.
  The stencil still has the agent run each card's gate itself.
  A break in a dependent package now surfaces at the plan-level verify instead of in the batch that caused it.
- **Reads are advice.** An entry without a path or `holds` is dropped rather than failing the report.
- **The `dag` weights** reuse the `wide` profile's in-session coefficients.
  Its two start coefficients are not measured.

## To check by hand

- The before-and-after measurements on one bench run were not made:
  start-of-batch context (sliced prompt), re-read tokens (journal reads) and test time per batch (narrower batch gate).
  Nothing in this change shows that any of the three improved.

## Merge danger

The change reaches Webster too: it shares `internal/batcher`, whose `Batcher` contract changes, and `batcher.yaml`.
It also shares the batch report in `internal/runplan`, so its reports now accept `reads`.

A hub that reconciles its config while on this change may gain the `dag` profile in `batcher.yaml`.
A revert does not remove it.
The config check builds every profile, so a binary without the `dag` batchifier refuses the file
even when no implementer names `dag`.

**Door:** two-way
**Blast radius:** batcher
