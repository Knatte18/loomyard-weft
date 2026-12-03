```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests.** I checked the tests of each behaviour the diff adds or fixes.

**Critical behaviour → the test that pins it**

1. **A key rates at its own share, with no one-point floor.** This is the burn overcount the commit's `Root-Cause` trailer names. It is pinned by the `TestMeasureRates` row `AShareUnderOnePointRatesAtTheShareNotAtOnePoint` (`forecast_test.go:76-80`), which wants 0.5. The old floor gives 1, so the row fails if the floor comes back.
2. **A key whose launches saw no rise falls through to the account's rate.** Pinned by the `TestMeasureRates` row `AKeyWhoseLaunchesSawNoRiseTakesTheAccountsRate` (`forecast_test.go:81-87`), which wants 1 where the old floor gives 2.
3. **Only the account's rate keeps the one-point bound.** Pinned by the existing row `AKeyActiveTwentyMinutesWithNoRiseRatesASessionAtThreeNotZero`. With the change, a zero-rise key falls through to the account, which is floored at 1 point over 20 minutes, giving 3. Without the account floor this row gets 0 and fails.
4. **The seven-day window refuses no session.** Pinned by the `TestAccountForecast_Refusal` row `ASevenDayForecastOverEveryTargetRefusesNothing` (`forecast_test.go:188-191`). Its seven-day forecast is 110 and it expects no refusal. The old every-window loop would refuse it at 110 &gt; 85, so it fails on a revert.
5. **The five-hour window refuses above `five_hour_target` and admits at it.** Pinned by the `TestAccountForecast_Refusal` rows `AFiveHourForecastAtTheTargetAdmits` (95 admits) and `NinetySixPercentWithNoRateRefuses` (96 refuses, with the full refusal text). Both are rows of the existing table, as the repository's test rules ask.
6. **The pick order and reservation follow the new admission.** Already pinned by `TestOrderCandidates` (`AnAccountThatAdmitsRanksAboveOneThatRefuses`, moved to 97), `TestClaude_ReserveAccount` (refusal at 98 and 97) and `TestClaude_ShowAccounts` (a full five-hour window). None of these lost an assertion: the seeded values were moved past the new target, the expected refusal text still matches exactly, and the totals are literals.
7. **A machine file that still sets the retired `claude.pacing.target` loads and reads it as absent.** No test pins this; the existing `retiredRows` table in `config_test.go:157-167` covers only the account keys. If it broke, the claude config would fail to load on that machine. That lands no wrong code, loses no data and corrupts no record or run state, so under the lens it is a missing single-key case and no finding.

**Narrow tests:** none. Every case the diff adds is a row in the existing table-driven test (`TestMeasureRates` or `TestAccountForecast_Refusal`), not a new test function.

**Findings:** none.

Tool calls:
- I read `forecast_test.go:127-260`. My context had only the diff hunks of `TestAccountForecast_Refusal`, so I needed the table's fixtures and its assertion logic to confirm that an empty `wantRefusal` asserts admission.

I created no throwaway repository.
