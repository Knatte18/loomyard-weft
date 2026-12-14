# Give a later review round the rulings recorded since the round before

A review round after the first lists the findings of the round before, with the record entries added since.
It did not list the rulings in the record's `## Rulings` section.
When a decision-class finding was ruled in scope at a circling decision and a ruling recorded right after said to leave part of that work unbuilt,
the next review saw only the in-scope mark, which tells it to carry the finding as fixer work.
Its carried finding's `fix` then asked the fixer to build what the ruling rejected,
and a fixer that did not search the record built it.

## What changes

- `discussionparser.RecordedRulings` reads every ruling block of a record by path, as its id and text.
- The round snapshot record (`round-<n>-snapshot.json`) gains `ruling_digests`, one SHA-256 per ruling block the record held at the round's start, written next to `added_decisions`.
- `BuildRoundContext` fills the new `RoundContext.Rulings` with the text of each ruling block whose digest the round before's snapshot does not hold, in record order.
  A ruling rewritten with a new call has a new digest and is listed again.
- The review's prior-findings block lists those rulings after the added entries, and states that a ruling wins over an earlier call on the finding it bears on, an in-scope call included.
  Each in-scope prior finding then carries a second mark: carry only what the rulings leave to build, quote the ruling in the carried finding's `fix`, and resolve the finding when they leave nothing to build.

The fixer reads only the review it fixes, so it gets the ruling through the carried finding's `fix`, which the review now quotes the ruling in.

## Design decisions

- The window is "recorded since the round before started", the same window the added entries use, rather than matching a ruling to a finding id.
  A ruling may bear on a finding without naming its id, and finding ids repeat across rounds, so the review judges which ruling bears on which finding.
- A snapshot written before this change has no `ruling_digests`, so the next round lists every ruling in the record; that only over-informs the review.
- A failed ruling read at a round's start is logged and records no digests, like the added-entry digests, and never fails the round.
- The issue also noted that a ruling's premise was not checked when it was recorded.
  This change does not check it: a ruling is one free-text line, and no code can test its premise.
  The fix step already tells the fixer to flag a ruling whose premise the code shows false instead of carrying it out.

## Tests

- `TestBuildRoundContext` row `RulingRecordedAfterAnInScopeCallIsListed` reproduces the case: a ruling held in round 1's snapshot, an in-scope circling decision on F2, then a later ruling; the context lists only the later ruling, and F2 stays in scope.
- `TestComposePrompt_PriorRounds` row `RulingRecordedSinceNarrowsTheInScopeCall` checks the ruling is listed once with the narrowing mark; the existing in-scope row checks the mark is absent with no ruling.
- `TestBurlerReviewProducer_Call_RecordsRoundSnapshot` checks the round start records the ruling's digest.

## Merge danger

**Door:** two-way
**Blast radius:** burler
