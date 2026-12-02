---
round: 1
focus:
  - "internal/websterengine/rebaseline.go `rebaselineBatches`: with kept batches that hold non-adjacent cards, does the regrouped tail still satisfy `CheckBatchOrder` when a tail card is depended on by, or depends on, a kept card? Settle whether a tail card can land after a kept batch whose card needs it, and what the refusal then says."
  - "The same function: a card id a kept batch records that the plan still holds but at a changed position or content. Settle whether the id lookup still refuses every case the old positional slice refused (removed, renumbered, reordered, inserted before a kept card), and whether a kept batch can silently shrink or reorder its cards without `changed` catching it."
  - "Code outside the diff that assumes webster batches are contiguous runs of plan.Cards now that `wide` uses `dag`: search `internal/websterengine`, `internal/runplan`, `internal/webstercli` and the loom Weave path for slicing by offset, first/last card ranges, or card-number adjacency, and settle whether any breaks on a batch of non-adjacent cards."
  - "`internal/batcher/template.yaml` `wide` profile on the `dag` batchifier: settle whether `dag` honours the profile's `batch_growth` and `orientation` start terms as the new comments, `NewDAG` doc and `doc.go` claim, by reading `internal/batcher/dag.go` and the dag estimator against those claims."
  - "Existing tests or fixtures that read the template's `wide` profile or the default `webster.batch_profile` and expected contiguous `cost` output (batcher, websterengine, webstercli, loom tests and golden files): settle whether any still assumes `cost` for `wide` and passes only by accident."
  - "Doc and comment claims the diff adds in `docs/overview.md`, `internal/batcher/doc.go`, `internal/websterengine/doc.go` and `rebaseline.go`: check each against the code, including the card-number and slug rule for kept cards and that the `cautious` profile keeps contiguous batches."
  - "Test economy of `TestRebaseline_CardSet` and `TestProfileWeights`: settle whether the added table row and the split assertions duplicate existing coverage, and whether the renumbered inserted-card and reordered-card rows still test the refusal their names state."
---

The decision record carries only the board entry under `## Goal`, so the answer key is that entry: give Webster a batchifier that groups by the `dag` graph and shared code while keeping the `cost` estimator's position terms.
The review range holds three code commits: the template switch, the rebaseline id lookup it forced, and the template test update.
