```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** check the correctness of the code changed by the F1–F9 fixes. This comes from reading the changed code in context; I made no tool calls, so I re-ran no tests.

I found no wrong result, no broken caller and no added test that passes with its defect in place. The one finding is about wording:

- **LOW**: the new sentence in `contracts/specs/shed-recipe-spec.md` (`operator_settles_setting` paragraph) and in `internal/shedadapters/doc.go` overstates the hold.
  - **Text:** the spec says a round with a `decision` or handed-over finding "is not escalated at once", and `doc.go` says "A round with a finding of class decision or a handed one is not escalated at once."
  - **Code:** `holdBeforeOperator` holds such a round only for a refused accept with budget left, or for an open `BLOCKING` entry of another class outside the soft-cap window with a verdict other than CONVERGED. Otherwise it reports `handled` false, and the round escalates and is accepted in the same call.
  - **Evidence:** the existing row "OperatorSettles passes a decision finding on and carries it over" expects `Done` from the first `Call`.
  - **Fix:** say that the round is escalated only once neither condition holds.

Two limits of the coverage, neither a finding:
- No test fails if the new `OperatorSettles` branch under `decisionRouteAccept` in `bouncerdecision.go` is removed.
- No test fails if the new events-file open in `ReadNewestTurn` is removed.

Tool calls: none, so no throwaway repository was created.
