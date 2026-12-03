```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour, name the test that pins it, and check whether the new tests fit the test-economy rules.

**Behaviours and the tests that pin them**
- The five-hour forecast refusal now reports the five-hour window's reset, not a passed stored block. Pinned by `TestClaude_ShowAccounts/AFiveHourRefusalIsBlockedUntilItsResetNotAPassedBlock` (accountverbs_test.go:449-453). On the old code this row prints the seeded passed block and fails. It is a report string only and not critical by the rubric's measure, but it is covered.
- A spent seven-day window reports the seven-day reset. Pinned by `TestClaude_ShowAccounts/ASpentWeekIsBlockedUntilTheWeekResets` (accountverbs_test.go:454-461). It fails on the old code the same way.
- A live usage-limit block reports the block's end. This was already pinned before the diff by `TestClaude_ShowAccounts/ItNamesTheRowTheSettingAndEachRegisteredAccount` (accountverbs_test.go:379-385).
- An account that admits a session shows `none`. This was already pinned before the diff by the `noRowTests` rows (accountverbs_test.go:496, 500, 514, 518).
- A fallback-cap refusal shows `none`. No test pins it. That is a single branch of a display string, not critical, so it is no finding.
- A five-hour refusal on an unread or expired window reports now plus 5h. No test pins it. It is a single display case, not critical, so it is no finding here; its correctness belongs to the code-correctness lens.
- `refusal` wrapping `refusalUntil`, which feeds admission and pick order. Admission and pick-order behaviour is unchanged, and the existing admit and order tests in the package still cover it. It needs no new test.

**Findings**

1. LOW, class `consistency`, at `internal/shuttleengine/claudeengine/accountverbs_test.go:449-453`, row `AFiveHourRefusalIsBlockedUntilItsResetNotAPassedBlock`.
   - Summary: this narrow row repeats the setup of the existing subtest `AnAccountThatAdmitsNoSessionIsTakenWhenNoOtherHoldsALogin` (accountverbs_test.go:418-436).
   - That subtest already seeds a five-hour window over the target, reset at now+1h, on account 1, and prints the same account line. It asserts only the last line.
   - The five-hour row's check could live there: seed a passed block in that subtest and also assert its third line. That leaves the new table only the seven-day row, or the seven-day check could become one more assertion too.
   - Evidence: accountverbs_test.go:418-436 against 442-486.

No other finding. The new rows are table-driven, use `t.Parallel`, assert exact equality with expected values built from literals (`now.Add(...)`), and would fail on the old code.

Tool calls:
1. Read accountverbs_test.go:340-440, the existing `TestClaude_ShowAccounts` subtests. My context held only grep hits for those lines, not their setup and assertions.

I created no throwaway repository.
