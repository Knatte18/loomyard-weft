```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 change (`riseOrigins`, two docs, the change description).

**MEDIUM: `riseOrigins` change in `internal/gatecli/ratchet.go` against its sibling `lackedBaselineCommit`.** One finding line can now credit a landing with a count baseline and also say the record does not name where that baseline was measured.

- **Input:** the finding's own old-record case. A baseline has processes 30, `CountsLoweredBy: "c4"` (c4 lowered only git calls) and `CountsSource.Processes == nil`. Processes rise on a branch that lacks c4.
- **First clause:** `lackedBaselineCommit` (`ratchet.go:341-347`) still takes `baseline.CountsLoweredBy` for any count rise. `CostFindingLine` then prints `this branch lacks c4, the landing that set that baseline` and switches to `costMergeWayForward`.
- **Second clause:** the same line goes on with `the processes baseline was measured in tier0 at a landing the record does not name`.
- **Effect:** c4 did not set the processes baseline, so the first clause is the same wrong attribution F1 was raised against. A baseline whose `CountsSource.Processes` names another commit gets the same two disagreeing clauses.
- **Scope:** the fix did not touch `lackedBaselineCommit`, and its use of `CountsLoweredBy` predates this fix. F1's `location` and `fix` name only `riseOrigins`.

No other findings:

- **Nil count source:** `origin.Source` stays zero, and `sourceText` renders ` at a landing the record does not name`.
- **Recorded count source:** it is copied as before.
- **CPU path:** unchanged.
- **Callers:** the only consumer of `Origins` is `originsText`, which handles a zero `Source`.
- **Tests:** the fix added none, so there is none to check against the defect.

Tool calls (1 of 6):
- `grep` for `.Source`, `.Origins` and `sourceText`, plus `internal/gateslot/budgetrecord.go:255-333`: my context held only `sourceText`, not the code that renders the origins and the lacked commit into the line.

I created no throwaway repository.
