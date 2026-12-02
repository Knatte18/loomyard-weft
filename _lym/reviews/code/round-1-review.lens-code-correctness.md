```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**List: function or branch, the case I ran, and the result**
- **`rebaselineBatches`, no recorded partition:** the code is unchanged, and it groups by identity. Correct.
- **`rebaselineBatches`, partition with no begun batch (keptCount 0):** the kept loop is empty and every plan card is in the tail, with `before` 0. That is the same as the old `plan.Cards[0:]`. Correct.
- **Kept batch `{01-json-flag, 03-added}` whose ids are all in the plan:** the batch takes its cards in recorded order, `BatchCardIDs` equals `pb.Cards`, and the tail is `[02-list-tests]` with `before` 1. Correct.
- **Kept id the plan no longer holds (one of two missing):** the card is dropped, the ids differ, and the run refuses with `ErrRebaselineCardSetChanged`. Correct.
- **All ids of a kept batch missing:** `now` is empty, so the text reads "no longer in the plan". `pb.Cards[0]` is safe because a recorded partition batch is never empty. Correct.
- **Card inserted, removed or moved at or before a kept card:** consecutive numbering renumbers the kept card, the id lookup misses, and the run refuses. Correct.
- **Tail card removed from between two kept cards (kept `{01, 03}`, `02` removed):** `03` becomes `02`, and the run refuses. That matches the doc's rule that every kept card keeps its number and slug. Correct.
- **Kept batch silently shrinking or reordering:** it cannot. The kept batch is rebuilt in `pb.Cards` order and compared to `pb.Cards`. Content edits stay pinned by the `CardHashes` loop in `Rebaseline`. Correct.
- **A plan card in both a kept batch and the tail:** prevented by the `kept` map. Correct.
- **Tail card that depends on a kept card:** the tail runs after the kept batches. Correct.
- **Kept card that depends on a lower-numbered tail card through an exact shared ref** (`03` uses or targets the same ref an edited `02` targets): `deriveEdges` gives a backward edge, and the run refuses with `ErrBatchOrder`. That refuses, but the way forward is wrong (finding 2).
- **Kept card that depends on a lower-numbered tail card through a covering or member-prefix ref, or a C# re-sign** (`03` targets `internal/x`, edited `02` targets `internal/x/y.go`): `refsIntersect` matches exact strings only, so `CheckBatchOrder` passes. Card 2 then runs after card 3, which the dag graph forbids. Incorrect (finding 1).
- **`Rebaseline`, the `current[n]` map keyed by first card number:** tail and kept batches hold distinct cards, and every begun batch is kept, so no key collides. Correct.
- **Tail position (`before` = `len(batches)`):** the tail's first batch is priced at kept count + 1. Correct.
- **`batchCards` on a non-contiguous tail subset with dag:** the graph is built over the subset, and edges to kept cards are irrelevant because those cards run first. Correct.
- **`TestProfileWeights` subtest:** the assertions match the template (wide is dag, cautious is cost, max_cards equal). Correct.

**Findings**

1. **MEDIUM, design:** `internal/websterengine/rebaseline.go:151` (`rebaselineBatches`).
   - The tail can now hold cards numbered below a kept card. The only check that a kept batch does not need a tail card is `CheckBatchOrder`. Its edges (`internal/websterengine/sequence.go:139-143`, with `refsIntersect` at `sequence.go:159-181`) match exact refs only.
   - The dag graph also links cards through covering refs, member-chain prefixes and C# re-signs (`internal/batcher/dag.go`, `buildCardGraph`, `refsOverlap`).
   - So an edited, unbegun tail card 02 whose new target a kept card 03 covers is accepted, and 02 runs after 03.
   - Before the diff this case could not happen, because the tail was always after every kept card.
   - Evidence: the runplan path, which keeps a begun batch in the same way, guards it with `batcher.UnmetDependency(plan, kept.Cards, remaining)` (`internal/runplan/pending.go:58`).
   - Fix: call `batcher.UnmetDependency` for each kept batch against the tail cards and refuse with `ErrRebaselineCardSetChanged`.

2. **LOW, design:** `internal/websterengine/rebaseline.go:205`, the `CheckBatchOrder` refusal (`internal/websterengine/sequence.go:44-49`).
   - When a tail card numbered below a kept card makes a backward edge, the refusal says to "fix the plan's card order so every card follows the cards whose targets it uses". But moving either card renumbers a kept card, which the card-set rule refuses.
   - The manual alternative, `lym webster run --fresh` "for a run that has not begun a batch", does not apply, because this run has begun one.
   - So the way forward cannot be followed. Before the diff this refusal was reachable only inside the tail, where reordering is allowed.

Tool calls: none; my context already held everything this lens needed. Throwaway repositories created: none.
