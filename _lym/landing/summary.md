# Close the fix row's resume refusal as already fixed by d2661462a

Closes #501

This change adds no code and no test: commit d2661462a, already on `main`, fixes the failure #501 reports.

In #501, a resume at `Code-Burler-Fix` after its bounce budget ran out halted with "round 1 has no accepted review".
The only counted `Stuck` the fix row returns is the exit for a finished fix whose verification failed.
That exit archives the round's review, fixer report and acceptance record,
so the resume found round 1 with no review.
d2661462a records a `gate_retired` flag in the round's snapshot record on that exit.
When `BurlerFixProducer` finds no accepted review, it checks that flag first.
If the flag is set, it hands on a `BudgetExempt` `Stuck` with an empty path, so the next round reviews afresh instead of refusing.
`TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` in `internal/shedadapters/burlerfix_test.go` covers the row's next call after that exit.

## Design decisions

- No other exit of the fix row both counts against its budget and archives the review,
  so #501 takes the path d2661462a fixes, and nothing is left to change.

## Merge danger

**Door:** two-way
**Blast radius:** none
