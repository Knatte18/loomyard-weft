# Close "round 1 has no accepted review" on resume as already fixed

Closes #501

This lands no code and no test: d2661462a, already on `main`, fixes the failure the issue reports.

The failure came from a fix that finished but failed its gate.
`BurlerFixProducer` then archived the round's review and returned a counted `Stuck`.
When that `Stuck` spent the bounce budget, the resume found no accepted review and halted with "round 1 has no accepted review".

Since d2661462a the round's snapshot record marks such a round `gate_retired`.
A resume hands on a `BudgetExempt` `Stuck`, spawns no fixer, and the next round reviews afresh.
`TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` covers this path.

The cause was traced by reading the code: the failed gate is the only path found where the fix row archives the review
and returns a counted `Stuck`.
The reported run was not reproduced.

A round retired before d2661462a carries no `gate_retired` mark, so a resume of it still halts.
The way forward in that message, a goto to the review row and then a resume, still applies.

## Merge danger

**Door:** two-way
**Blast radius:** none
