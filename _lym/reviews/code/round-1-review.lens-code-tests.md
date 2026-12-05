```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **An account without room for the whole session is passed over, and the launch goes to an account that has room.** Pinned by `TestClaude_ReserveLaunchRoom/ASessionExpectedToOutrunTheFirstAccountsWindowIsReservedOnOneWithRoom` (`internal/shuttleengine/claudeengine/launchroom_test.go:95`). The test would fail in each of these cases:
   - `fitOrder` sets no refusal.
   - The stable sort leaves a fit-refused account in front.
   - `admitAndReserve` or `ReserveLaunchRoom` drops `expected`.
   - Its unknown-time row also pins that a time of 0 leaves the old order alone.
2. **No start without room: when no account fits, the ask is refused and the launch waits.** `chosen.refusal != ""` refuses the ask (`accountreserve.go`), and that path already existed. The existing subtest `ALaunchNoAccountAdmitsWaitsUntilOneHasRoomAndThenReservesIt` (`launchroom_test.go:54`) pins the refuse-and-wait path. `TestAccountForecast_FitRefusal` (`forecast_test.go`) pins the new refusal source:
   - five-hour over target: 114%
   - seven-day over limit: 101%
   - a window that resets before the session ends is forecast only to its reset
   - pacing off has room

   `TestRunner_Start_WaitsForAccountRoom` (`internal/shuttleengine/accountroom_test.go`) pins that nothing is prepared before admission. Covered.
3. **The runner hands the estimate to every ask.** Pinned by `TestRunner_Start_WaitsForAccountRoom`, row `ALaunchRefusedThriceStartsAtTheFourthAskEachCarryingTheEstimate`. Its other rows assert 0 at every ask. The check loop can't pass vacuously, because the gap assertion forces the asks to happen. Covered.
4. **Only sessions ended done add a span.** Pinned by `TestLaunchEstimator` (`internal/shedadapters/sessionusage_test.go:234`). If the stopped 5h session `s3` counted, the first assertion would see three spans and a known estimate, and fail. Covered.
5. **The history keeps the ten newest spans per key, and the median comes from them.** Pinned by `TestExpectedSessionTime/OnlyTheTenNewestSpansOfAKeyAreKept` and its median rows (`internal/shedrun/usagehistory_test.go`). Covered.
6. **A key with fewer than three spans falls back to the forecast alone.** Pinned by `TestExpectedSessionTime/TwoSpansAreTooFew` and by `TestLaunchEstimator`'s first assertion. Fallback at the engine is pinned by the `AnUnknownTimeTakesTheFirstByTheForecast` row of the subtest in item 1. Covered.
7. **A corrupt or unreadable history never fails a launch.** No test pins it. `LaunchEstimator` logs the error and returns 0; only `ExpectedSessionTime`'s error naming is pinned. This is a single error branch that loses no data or record, so it is not a finding.

Expected values are literals throughout (114, 101, 20m, 25m, 15m, account "2"), so no test is tautological. `usagehistory_test.go` uses `package shedrun`, as all 15 shedrun test files do.

**Findings**

- **NIT · consistency · `internal/shuttleengine/claudeengine/forecast_test.go` · `TestAccountForecast_FitRefusal`, row `ASessionOfOneHourFitsAtFiftyEight`:** this row pins nothing the row `ASessionOfFourHoursForecastsEightyTwoAndFits` doesn't. Both use the same usage, rate and no active launches, and both fit; the four-hour row is the stricter case of the same rule. Drop the one-hour row. Evidence: diff piece `010`, `forecast_test.go` hunk, the two rows at the top of the table.

No other finding.

Tool calls:
- 1 Bash: grepped the `package` clause of `internal/shedrun/*_test.go` and the subtest names of `launchroom_test.go`. My context had neither the package's test-package convention nor the full subtest list, and I needed both to judge which existing subtest pins the refuse-and-wait path.

I created no throwaway repositories.
