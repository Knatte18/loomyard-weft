# Let Weaver's re-entry build cards added to the plan after a stop

A Weaver run that had stopped refused any plan holding a card outside its recorded batches.
The only ways on were to take the added cards out again or `lym weaver reset`, which discards every finished batch.

Re-entering a stopped run now keeps every batch up to the last begun one as recorded, and batches the plan's other cards after them.
A run resumed with an attempt still in flight does the same.
A stop at the plan-level verify goes back to batching when the plan holds a card not yet built, and the verify runs after those cards.

These plans are still refused, and the refusal names restoring the plan or `lym weaver reset`:

- one that removes, renames or renumbers a card of a begun batch;
- one that makes a card of a begun batch depend on a card that runs after it;
- one that edits the text of a card whose batch is done.

## Design decisions

- The rule that keeps the begun batches moves out of Webster's rebaseline into `runplan.KeepBegunBatches`, and both implementers use it.
  Webster's behaviour and refusal texts are unchanged.
- With that rule, a card no batch has begun may also be removed or reordered before a re-entry, which Weaver refused before.
- The check for edited done cards now runs at every re-entry.
  Before, a re-entry recorded the edited plan as its new baseline without it, so the edit went unseen.
- A re-entry after a needs-parent stop now refreshes the recorded card hashes of the asking batch.
  Otherwise an accepted edit to its card would read as an edit to built work once the batch is done.
- Verify fixers that ran before the cards were added still count toward the ladder.
  When all were spent, a verify that fails after the new cards stops the row, and the next re-entry gets one fixer on the last rung.
- Plan amendments are not refused ahead of a plan review, since the run now takes the cards such a review adds.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
