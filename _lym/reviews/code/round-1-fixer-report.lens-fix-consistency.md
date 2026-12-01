```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The doc line on `SettleRefused` (`internal/runpusher/parent.go:677`) now matches its code. The return is `owed(unsettled)` only on the path where `held.standing()` is true and `held.record` succeeded. The cleared-refusal path returns only `clearRecordedGap`'s error. Its caller `settleIfRefused` (`internal/beamcli/dobbydeps.go:363-374`) logs any error as `a refused parent target was not settled` and has no comment that depends on the old behaviour.

Two observations, neither a finding under the rubric:
- The test for the F1 landing (`AFailedDoneWriteHoldsBackNoPushOfALaterLanding`) still uses its hand-written `DoneWrite` stand-in. The new `failDoneWriteOf` helper could replace it. That is F1's decision, which the fixer leaves to the parent.
- `RecordLanding`'s doc comment (`parent.go:733-736`) still agrees with the new test row for a done run whose tip origin lacks. The change set leaves its fail-open sentence uncovered, which was the review's optional row.

Calls made (1 of 6):
- Read `internal/beamcli/dobbydeps.go:340-385`. The context lacked the caller `settleIfRefused`, which depends on the changed `SettleRefused` contract.

No throwaway repositories created.
