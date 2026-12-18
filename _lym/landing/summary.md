# Hand on a round the fix row retired after a failed gate

Closes #496

## What changes

When a finished fix fails its gate after its re-prompts, `BurlerFixProducer` archives the round's review, fixer report and acceptance record.
It returns a counted `Stuck` with an empty path, so the next round reviews afresh.
If that `Stuck` spends the row's bounce budget, the run blocks at the fix row with the round already archived.
A resume then calls the row again, finds no accepted review for the round, and halts failed with "round N has no accepted review".
Its way forward, a goto to the review row and a resume, repeats a step that was already taken.

The round's snapshot record (`round-<n>-snapshot.json`) now carries a `gate_retired` flag:

- The gate-failed exit sets it after archiving the round.
  A failed write is logged and never fails the round.
- On a call that finds no accepted review, the row checks the flag first.
  When it is set, the row hands on `Stuck` with an empty path, `BudgetExempt`, and a reason naming the retired round.
  It spawns no fixer, and the next round reviews afresh, as the counted `Stuck` would have.
- The flag is cleared when the next fix over the round starts, and when a round is refused for its missing fan names, since that refusal archives the round again.
- A round archived by a changed review never sets the flag, so it still halts with the refusal and its way forward.
- A read failure of the record logs a warning and reads as unset, so the refusal stands.

`doc.go` and the affected comments describe the new hand-on.

## Design decisions

- The mark lives in the existing snapshot record rather than in a new file.
  The record is already tracked with the round and written through `internal/state`, so a binary that does not know the key leaves it intact.
- The hand-on is `BudgetExempt` so that a resume after budget exhaustion does not block the row again at once.

## To check

- Nothing was run by hand beyond the tests.
  `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` now makes the row's next call after each exit:
  the gate-failed exit hands on `BudgetExempt` with an empty path and spawns no fixer, and the changed-review exit still refuses.

## Merge danger

**Door:** two-way
**Blast radius:** shedadapters
