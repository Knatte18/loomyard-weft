```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it:**
- **The fallback cap lifts for an unrated account once its five-hour reading's reset has passed.** This is the fixed bug, so it broke before. The pin is the row `AFiveHourReadingWhoseResetPassedLiftsTheCapOfAnAccountWithNoRate` in `TestAccountForecast_Refusal`, `internal/shuttleengine/claudeengine/forecast_test.go:221-228`.
  - The row has `active: 4`, which is at or above the shipped cap of 2, and its five-hour `ResetsAt` is 8h in the past.
  - On the old `refusalUntil` (`forecast.go:312` before the diff), `!f.rated && 4 >= 2` gives the refusal "no rate is measured", while the row wants it empty, so the row fails on the old code.
  - With the fix, `fiveHourResetSinceRead` returns true and the account admits. The row also asserts the five-hour forecast as 0, which ties the lift to the forecast's fresh reading.
- **The cap still holds for an unrated account whose five-hour reading is live, with its reset ahead.** This guards over-admission, and a wrong condition here would admit runs without a measured rate. The pin is the existing row `ARiseOfZeroUnderTheMinimumRefusesAThirdSession` (`forecast_test.go:216-219`): `windowsRecord(fiveReset, ...)` with the reset 4h ahead, `active: 2`, and the row wants "no rate is measured".
- **The cap still holds for an account with no reading at all.** The pin is the new row `AnAccountWithNoReadingAndNoRateRefusesAThirdSession` (`forecast_test.go:220`).
  - No existing row covers an empty usage record with `active` at or above the cap. The closest is `ARiseOfZero…RefusesAThirdSession`, which holds a live reading, so the new row is not a duplicate.
  - It sits as a row inside the existing broad table, not as a test of its own, so it fits the test-economy rule.

**Narrow tests the diff adds:** none. Both additions are rows in the existing table test `TestAccountForecast_Refusal`, and the diff adds no new top-level test.

**Loosened checks:** none. No existing assertion, tolerance or limit was widened or removed. The doc-comment line at `forecast_test.go:142` was extended to match the new behaviour, and the test still checks what its name and comment state.

**Findings:** none.

**Tool calls:** none. My context already held the diff, `forecast.go` and the test table.

**Throwaway repositories created:** none.
