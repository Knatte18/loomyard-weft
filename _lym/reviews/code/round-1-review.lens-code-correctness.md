```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes through concrete inputs.

**Function / branch, the case run, verdict**

- **`rateOf`, every map empty** (no samples): both key tallies are zero-valued, and `account.active` is 0 and below the minimum. It returns `(0, false)`. Correct.
- **`rateOf`, kind-and-model key with active time ≥ min and rise &gt; 0** (`buildOpus` 1h, share 0.5): it returns 0.5/h. Correct, and it matches the new row.
- **`rateOf`, kind-and-model key with active time ≥ min and rise 0, kind key also 0, account rise 1 over 1h**: both key tallies are skipped and it returns the account's 1/h. Correct as written.
- **`rateOf`, a dozen concurrent zero-rise keys of 20 minutes each**: the account's rise is 0 over 4 launch-hours, so each key gets max(0,1)/4 = 0.25/h. Twelve of them sum to 3/h, which is the account's one-point bound over the 20 minutes. Correct, with no overcount.
- **`rateOf`, quiet key measured at a different time from the heavy key** (rate span 1h): build runs 20 minutes alone and rises 6 points; review runs 40 minutes alone and rises 0. Review's keys reach the minimum but have zero rise, so review takes the account's 6/1h = 6/h. Its own measured share is 0, and the old floor gave 1/0.67h = 1.5/h. With 1 build and 3 reviews active, the burn is 18 + 18 = 36/h, though the samples show about 18/h. **Overcount: a finding.**
- **`rateOf`, kind-and-model key short of the minimum but kind key ≥ min with rise &gt; 0**: it takes the kind's share rate. Correct.
- **`rateOf`, key with a tiny positive rise** (0.01 over 1h): it rates at 0.01/h with no floor, and concurrent sums stay true to the rise. Correct.
- **`forecastAccount` and `rated`**: unchanged. `rated` still means the account's active time reached the minimum, which matches the account branch of `rateOf`. Correct.
- **`refusal`, five-hour window lacking** (plan reports only seven-day): it skips the pacing check and goes to the fallback-cap check. Correct, as documented.
- **`refusal`, account with no readings** (`usage.Windows` empty): `lacking` is false and `used` is 0, so the forecast is burn × horizon. Correct.
- **`refusal`, five-hour forecast exactly 95** (target 95): `95 &gt; 95` is false, so it admits. Correct per the stated rule. `NinetySixPercentWithNoRateRefuses` gives the refusal text "five_hour forecasts 96% … target of 95%". Correct.
- **`refusal`, `f.window(fiveHourWindow)` lookup**: `windows` is built from `accountWindows`, which always holds `five_hour`, so the index is never -1. Correct.
- **`refusal`, seven-day reading used = 100, five-hour 0%, no `BlockedUntil` recorded**: the seven-day window is never consulted, so it admits. `BlockedUntil` is set only after a launched session hits the limit (`recordBlocked` is called only from `accountswitch.go:54`). **Admits an exhausted account: a finding.**
- **`orderCandidates` with that exhausted account A** (week 100%, five-hour 0%, horizon 5h) **against B** (week 50%, five-hour 50%, reset 72h away):
  - A scores `window_room` (95−0)/5 = 19 and `weekly_spend` 0, total 19.
  - B scores `window_room` 9 and `weekly_spend` about 0.7, total about 9.7.
  - Both admit, so A ranks first and the pick launches onto an account that is out of weekly quota. Part of the same finding.
- **`resolvePacing`, `FiveHourTarget` of 0, −1, 100.5**: each is refused with a message naming `claude.pacing.five_hour_target` and suggesting the example 95. A target of 100 passes. Correct per its contract.
- **`resolvePacing`, machine file holding only `pacing: {target: 85}`**:
  - `ValidateMachine` finds `pacing.target` covered by a retired key of the machine category and admits it (`layers.go:427-431`).
  - `FillMissing` fills `five_hour_target` with 95.
  - Unmarshalling drops `target`, and the load passes.
  - The operator's 85 is silently replaced by 95, with no warning.

  Correct per the stated "reads as absent". The missing warning is outside this lens; another lens or the handler owns it.
- **`weeklySpendScore` and `windowRoomScore`**: only the target symbol changes. In the `ShowAccounts` row, five-hour is 100 and resets in 1h, so the horizon is 1h and the score is (95−100)/1 = −5. That matches the test's expected −5. Correct.
- **`forecastText`**: unchanged. A refused reservation now shows "5h 97%" in the test record, where the seven-day window is absent. Correct.

**Findings**

1. **MEDIUM — design** — `internal/shuttleengine/claudeengine/forecast.go:104-110` (`rateOf`).
   A key that met the minimum active time with zero rise now takes the whole account's average rate, and that average includes other keys' rise from other times. A quiet key measured apart from the heavy keys is rated far above its own measured share: 6/h against the old 1.5/h in the case above. Summed over active launches, the burn overcounts the account's real rise, which is the overcount the board entry asks to fix.
   Evidence: `forecast.go:85-90` shares a pair's rise only among the launches at its later sample, so a zero-rise key's samples saw no account tick. `forecast.go:109-110` then hands it `max(account.rise,1)/account.active`.
   Suggested fix: rate such a key at the lesser of the account's rate and one point over its own active time.
2. **MEDIUM — design** — `internal/shuttleengine/claudeengine/forecast.go:216-221` (`refusal`), together with `pickorder.go:86-96`.
   An account whose seven-day reading is already at 100%, with no recorded usage-limit block, is admitted. It can also rank first, because `window_room` is high while the five-hour window sits idle and `weekly_spend` only scores it 0. Dobby and auto picks then launch onto an account that has no weekly quota left. The board entry removes the weekly *forecast* from admission, not a limit the account has already reached.
   Evidence: `accountstore.go:143` `recordBlocked` is called only from `accountswitch.go:54`, after a launched session hits the limit. The diff's `accountverbs_test.go:384` moved the refusal row from `seven_day` 100 to `five_hour` 100, because a full week no longer refuses.

**Tool calls**

- `grep`/`sed` over `internal/configengine/layers.go` for `ValidateMachine`'s retired-key branch. My context held only its doc comment, not the branch that admits `pacing.target` in the machine layer.

I created no throwaway repositories.
