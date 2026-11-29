```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of this round's fix change set (fix-code-correctness lens).

One finding.

**MEDIUM: `PendingPartitionKeepingBegun` and the new "begun batch is never regrouped" branch in `beginBatch` can run a card ahead of a card it now depends on.**
- Case: the dag batchifier begins `{1,3}` and leaves card 2 out, for example because it is over budget. The batch stops. Plan review then adds to card 3's `**Uses:**` a ref that card 2 edits, an existing symbol, so I don't expect dispatch resolution to object (not run).
- Re-entry: `reenter` carries the edit forward. `openBatch` returns `{1,3}`, which is kept as `fresh[0]`. Card 2 is batched afterwards, and nothing checks the dag edge 2→3.
- Result: card 3 runs before card 2. The old code regrouped and refused here; the new code proceeds silently.
- Conflicts with: `internal/batcher/batcher.go` ("No card runs in an earlier batch than a card it depends on") and the change description ("no card ever runs in an earlier batch than a card it depends on").
- The F2 `fix` key asked for the batch to be kept without saying anything about this case. A guard (refuse when a begun card depends on an unbuilt card outside the batch) or a stated exception in the docs would close it.
- `StoppedBatchKeepsItsCardsWhenAPlanEditWouldRegroupThem` edits only a card outside the begun batch, so it does not cover this.

I found nothing else wrong in the other changed functions. By reading them (no tests run by me), each new test row would fail with its defect in place. The stencil's `lym gate card-verify <card id>` accepts the `N-slug` id the card gate names and needs no Webster state.

Tool calls:
1. Read `internal/gatecli/cardverify.go`: my context lacked it, and I needed it to check that the stencil's new command works from a Weaver strand.
