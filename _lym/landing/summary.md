# Let a stopped Weaver run build cards added to the plan

A plan amended after a Weaver run had stopped could gain cards that the run then refused,
because they were in no recorded batch.
The only ways forward were to take the cards out again or to reset Weaver, which discards the finished commits.

Re-entering a stop now keeps every batch up to the last begun one as recorded,
and batches the plan's other cards, added ones included, after them.

## Behaviour of a re-entry

- Cards that are not in a begun batch are batched again, so they may also be removed or moved.
- The re-entry refuses a plan that changes the card set of a begun batch or the text of a done batch's card.
  It also refuses one in which a card of a kept batch now depends on a card outside the kept batches.
- Resuming an attempt that was in flight at a crash makes the same refusals.
  An edit to a done card's text was previously adopted there without notice.
- A verify stop whose plan has cards still to build is cleared, and those cards are built before the verify runs again.
  Verify fixers that already ran still count toward the ladder,
  so a verify that fails after the new cards stops the run at once when every rung is spent.

## Design

The rule for keeping begun batches moves out of Webster's rebaseline into `runplan.KeepBegunBatches`,
which Webster and Weaver both call.
Each caller keeps its own error and way forward.

The run state gains a `fixCommits` field.
It keeps the summary lines of verify fixers' commits that are followed by a later batch,
which the run summary would otherwise drop.

## To check by hand

- In `internal/weaverengine/resume.go`, `resumeAttempts`:
  check that an edit to a done batch's card cannot be accepted unseen when an in-flight attempt is resumed,
  including that the refusal comes before any attempt is resumed, since a passing attempt restamps the card hashes.
- In `internal/weaverengine/run.go`, `beginBatch`, with `writeSummary` in `verify.go`:
  check that the run summary keeps the `Pattern-Departure:` trailers of verify fixers that ran before added cards.
  A test covers their `fix:` commits, and none asserts the trailers.

## Merge danger

**Door:** two-way
**Blast radius:** implementers
