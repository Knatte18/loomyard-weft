```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that were carried out as proposed (F1–F4).

no findings

- **F1:** the empty-directory row passes on the real code and fails once the `Reviews` and `Durable` checks become existence checks. The shortened doc sentence is still true.
- **F2:** the two claims I checked hold. `planparser` still tests the out-of-range insert, and the `!found` case of `joinPartsVerb` is redundant with the current-row check.
- **F3:** `resume_test.go` uses none of the `shedfake` row's names, and it still uses names from the two other rows that list it (`countingProducer`, `fakeAlwaysDoneProducer`, batcher config).
- **F4:** removing the blank lines changes nothing but layout, and the gate passed.

Tool calls (1):
- I grepped `internal/loomrecipe/resume_test.go` for the inventory rows' names and `internal/planparser/*_test.go` for `ErrRenumberPosition`, because my context showed neither file's matches for these.

I created no throwaway repositories.
