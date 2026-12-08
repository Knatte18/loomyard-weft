```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked each behaviour the diff adds or fixes for a test that would fail if it broke, and looked for narrow or redundant tests.

**Behaviours and the tests that pin them**

1. **A five-hour window the plan lacks scores as full room** (`windowRoomScore` no longer returns 0 for it).
   - Pinned by the new `TestOrderCandidates` row `AnAccountWhosePlanReportsNoFiveHourWindowWithLessWeeklyUseRanksFirst` (`pickorder_test.go:68-71`).
   - If the window scored 0 again, account 1's total would be weekly 1.217 + 0, below account 2's 0.683 + 0.989, so the row would fail.
   - Also pinned by `TestClaude_AccountOverview`'s literal `window_room 1 × 1` for B [2] (`accountverbs_test.go:271`).

2. **Both factors are scaled to an even reference, so weekly headroom carries a real share** (the `evenPace` divisor and the window-room share of the target over the share of the horizon).
   - Pinned by the new row `MoreWeeklyHeadroomPerHourOutweighsALittleLessFiveHourRoom` (`pickorder_test.go:72-76`). Under the old points-an-hour scale, account 2's window room (about 94) beats account 1's (75), so the row fails.
   - Also pinned by the literal reasons in `TestClaude_AccountOverview` (`accountverbs_test.go:271,284`: 134.4 and 1.16) and in `TestClaude_ShowAccounts` (`accountverbs_test.go:431`: -0.05).
   - Each expected value is a literal that I recomputed by hand from the fixtures, not by calling the code: 80/1/(100/168) = 134.4, (95-40)/95 × 1/0.5 = 1.158, (95-100)/95 = -0.053. None is tautological.

3. **An expired five-hour reading reads as a fresh, unused window.** The diff relies on this but does not change it.
   - Pinned by the existing `TestAccountForecast_Refusal` row `AReadingWhoseResetPassedReadsFresh` (`forecast_test.go:208-210`).
   - Window room is a pure function of that forecast, and row 2's ordering covers how it scores.

4. **A window the account never reported does not bind.** Also existing behaviour the diff leans on.
   - Pinned by `AWindowTheAccountNeverReportedNeverBinds` (`forecast_test.go:212-213`).

5. **`mergeUsage` keeps every window, so an expired reading is never dropped.** This is unchanged code that the change description cites.
   - Pinned by the existing table test at `accountstore_test.go:49`.

**Changed fixtures and expectations**
- In `TestClaude_SetAccount`, the row `AutoClearsThePinAndResolvesTheSettingUpTheHub` gains `"2": seven(10)` (`accountverbs_test.go:180`). The row still checks what its name states: auto clears the pin and resolves to B. Without the added usage, account 1's 5% of weekly headroom one hour before its reset would score 8.4 under the new scale and win, so the fixture keeps the row's intent rather than loosening a check.
- `TestClaude_AccountOverview` still pins the next pick and its reason, with the new literal values. Its name and doc comment still hold.

**Narrow or redundant tests**
- None. The two new cases are rows in the existing broad `TestOrderCandidates` table, not new top-level tests.
- Each row fails on a different regression: the first on scoring a lacking window as 0, the second on the old scale. They duplicate no existing row.

**Findings:** none.

Tool calls:
1. Searched `forecast_test.go` for tests on expired or never-reported windows: my context had not read that file, and I needed to know which test pins the expired-reads-fresh behaviour the diff relies on.
2. Read `forecast_test.go:195-224` to confirm those two rows' fixtures and expectations.

I created no throwaway repository.
