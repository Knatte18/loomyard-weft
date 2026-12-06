```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run, function or branch by function or branch**

- **`fiveHourResetSinceRead`, nil `usage.Windows`** (an account with no reading): `read` is false, so it returns false and the cap holds. Correct per the record's "An account with no reading at all keeps the cap".
- **`fiveHourResetSinceRead`, windows holding `seven_day` only** (the plan lacks five-hour): `read` is false, so the cap holds. This matches the record, and the summary states it.
- **`fiveHourResetSinceRead`, `ResetsAt == 0`**: `time.Unix(0,0)` is in the past, so it returns true.
  - `forecastAccount` (forecast.go:193-197) reads the same window as fresh, because `read && reset.After(now)` is false: used 0 and the whole length left.
  - The two agree.
  - The usage writer refuses a nil `resets_at` (accountverbs.go:432), so zero arrives only as a reported 0.
- **`fiveHourResetSinceRead`, `ResetsAt == now.Unix()` with sub-second `now`**: `!After(now)` is true, so it returns true. The forecast uses the exact negation, `reset.After(now)`, and so does the `until` test at forecast.go:302. The boundary is identical on all three. Correct.
- **`fiveHourResetSinceRead`, `ResetsAt` ahead of `now`**: it returns false and the cap holds, with `refusalUntil` unchanged from before. Correct.
- **`refusalUntil`, cap lifted, unrated, four active launches, five-hour reset 8h ago, seven-day at 27%:**
  - No key reaches the minimum active time, because `byKindModel` and `byKind` time is a subset of `account` time. So `rateOf` gives 0 for every launch, the burn is 0 and the five-hour forecast is 0 ≤ 95.
  - `weekSpent` is false. The cap is skipped, so it returns `""` and a zero time. Correct per the record's added entry.
  - The lifted five-hour forecast can never refuse an unrated account, so only the seven-day limit and `beam.max_runs` bound it. The record states this ("admits by the forecast and the seven-day limit alone, up to beam.max_runs"), so it is no finding.
- **`refusalUntil`, cap lifted, seven-day window at 100%:** `weekSpent` refuses first with the reset time. The seven-day limit still binds. Correct.
- **`refusalUntil`, cap lifted, a later status line writes a live five-hour reading:** `fiveHourResetSinceRead` turns false and the cap applies again to further sessions at `running >= fallbackCap`. Running sessions are untouched. This is consistent, with no state left inconsistent, since the function writes nothing.
- **`refusalUntil`, the cap's refusal time:** still `time.Time{}`, unchanged. Correct.
- **Callers:** `refusal`, `accountadmit.go:36`, `pickorder.go:157` and `accountverbs.go:207` all reach the cap only through `refusalUntil`. One change covers admission, the pick order and `beam status` alike.
- **Test row `AFiveHourReadingWhoseResetPassedLiftsTheCapOfAnAccountWithNoRate`:**
  - The old code has `rated` false and running 4 ≥ 2, so it refuses and the row fails there. The new code admits.
  - The expected forecasts, five-hour 0 and seven-day 27 with burn 0, match the forecast code.
- **Test row `AnAccountWithNoReadingAndNoRateRefusesAThirdSession`:** a zero `usageRecord` gives fresh, non-lacking windows. `rated` is false, `fiveHourResetSinceRead` is false, and running 2 ≥ 2, so it refuses. Correct.

**Findings:** none.

One thing considered and not raised:
- An account whose five-hour and seven-day readings have both reset knows as little of its use as one with no reading. Yet it loses the cap while the account with no reading keeps it.
- The record's added entry sets exactly this split, so a finding here would be one against the answer key, which the rubric forbids.

**Tool calls:** none made. No throwaway repository was created.
