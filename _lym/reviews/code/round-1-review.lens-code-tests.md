```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **Each ask for account room carries the expected session time.** Pinned by `TestRunner_Start_WaitsForAccountRoom`, row `ALaunchRefusedThriceStartsAtTheFourthAskEachCarryingTheEstimate` (internal/shuttleengine/accountroom_test.go, diff 009 lines 113–139).
2. **No start until an ask is admitted.** Pinned by the same test. It is behaviour from before the diff, unchanged.
3. **The fit check passes over an account the forecast admits but that has no room, and takes one with room.** Pinned by `TestClaude_ReserveLaunchRoom/ASessionExpectedToOutrunTheFirstAccountsWindowIsReservedOnOneWithRoom` (launchroom_test.go, diff 010 lines 293–341).
4. **With a known time and no account with room, the launch is refused, nothing is reserved and a wait is kept.** No test pins this (see finding 1).
5. **Each window is forecast to the earlier of the session's end and the window's reset; five-hour bound is the target, seven-day bound is the limit; pacing off has room.** Pinned by `TestAccountForecast_FitRefusal` (forecast_test.go, diff 010 lines 153–231).
6. **Only a session ended done adds a span, keyed by recipe, profile, row and role.** `TestLaunchEstimator` pins done-only and the role (sessionusage_test.go, diff 007 lines 104–144). `TestExpectedSessionTime/SpansOfAnotherRoleOrProfileNeverCount` pins the profile. Neither varies the row or the recipe, but that is a single key case, so no finding.
7. **Median over the newest ten spans, unknown below three.** Pinned by `TestExpectedSessionTime` rows `TwoSpansAreTooFew`, `ThreeSpansGiveTheirMedian`, `FourSpansGiveTheMeanOfTheMiddleTwo` and `OnlyTheTenNewestSpansOfAKeyAreKept` (usagehistory_test.go, diff 008 lines 141–220).
8. **A corrupt history does not fail a launch.** `ExpectedSessionTime` naming the decode error is pinned by `AHistoryThatDoesNotDecodeIsNamed`. `LaunchEstimator` turning that error into an unknown time has no test; it is a single branch, so no finding.
9. **Concurrent writes to the history are serialized by its lock.** No test, but the lock belongs to `state.UpdateJSON`, so this is not the diff's own behaviour. No finding.
10. **Each CLI wires `SetLaunchEstimate`.** No test. If it broke, the feature would silently fall back to today's admission; no wrong code lands and no data is lost. No finding.

**Findings**

1. **MEDIUM, design.**
   - Location: internal/shuttleengine/claudeengine/launchroom_test.go:293
   - Summary: the entry's core guarantee has no test. That guarantee is that a known expected time with no account having room refuses the launch, reserves nothing and records the fit reason in the wait.
   - Detail: the new subtest drives only admitted cases, where account 2 has room (diff 010 lines 309–311). If `fitOrder` failed to put the fit refusal on the chosen candidate when every account lacks room, an agent would be reserved and start work it cannot finish, and no test would fail. The refusal path of `admitAndReserve` (accountreserve.go, `if chosen.refusal != ""`) is pinned only through horizon refusals.
   - Fix: add a row to the new subtest where both accounts lack room for a four-hour session. It should assert `!room.Admitted`, no reservation in the ledger, and a wait whose reason is the fit refusal text.
2. **LOW, consistency.**
   - Location: internal/shuttleengine/claudeengine/forecast_test.go:184
   - Summary: row `ASessionOfOneHourFitsAtFiftyEight` duplicates row `ASessionOfFourHoursForecastsEightyTwoAndFits`.
   - Detail: both take the same has-room branch on the same window and rate, and the four-hour row is the stricter of the two. Drop the one-hour row (diff 010 lines 184–190).

Tool calls: none. My context already held every file the lens needed. I created no throwaway repository.
