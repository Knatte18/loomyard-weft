```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes with concrete inputs.

**List: each function or branch, the case I ran, and the result**

- **`fallbackCapHolds`, `f.rated` true:** returns false before reading usage. This matches the old `!f.rated && …` short-circuit. Correct.
- **`fallbackCapHolds`, no five-hour reading:** `read` is false, so `!read` makes it true and the cap holds. The old code gave the same result: `fiveHourResetSinceRead` was false, so the cap held. Correct.
- **`fallbackCapHolds`, live reading at 60 with `fallbackFrom` 50:** `!read` is false. `After(now) && 60 >= 50` is true, so the cap holds. Go binds `&&` tighter than `||`, so the expression parses as `!read || (live && used >= from)`, which is what was meant. Correct.
- **`fallbackCapHolds`, live reading at exactly 50 (the edge):** `>=` makes it true, so the cap holds. The row `AFiveHourReadingAtTheFallbackThresholdKeepsTheCap` pins this. Correct.
- **`fallbackCapHolds`, live reading at 1:** false, so the cap lifts. The row `AFiveHourReadingNearlyEmptyAfterItsResetLiftsTheCapOfAnAccountWithNoRate` (4 active, forecast 1) pins this. Correct.
- **`fallbackCapHolds`, reset passed, used 95 or 40:** `After(now)` is false, so the result is false and the cap lifts. Same as before. Correct.
- **`fallbackCapHolds`, `ResetsAt` equal to now, or `ResetsAt` 0:** `After` is false, so the reading counts as reset and the cap lifts. The old code did the same (`!After(now)`). Correct.
- **`fallbackCapHolds`, `fallbackFrom` 0 with a live reading at 0:** `0 >= 0` is true, so the cap holds. This matches "At 0 the cap holds at any use". Correct.
- **`fallbackCapHolds`, plan lacks `five_hour` but reports `seven_day`:** no reading, so the cap holds while the account has no rate. This is unchanged from the old code. Correct within this lens.
- **`refusalUntil` cap branch, 2 active and nothing reserved:** the text ends `running build 2; reserved none`. `kindCounts(nil)` returns nil, and `kindCountsText` turns nil into `none`. Correct.
- **`refusalUntil` cap branch, 1 active and 1 open reservation, no reading:** the five-hour forecast is 0, so it is not refused; `weekSpent` is false; the cap holds and `running` is 2, so it refuses with `running build 1; reserved build 1`. The until time is zero, as documented. Correct.
- **`refusalUntil` ordering:** the cap check still runs after the block check, the five-hour forecast check and the `weekSpent` check. Unchanged. Correct.
- **`resolvePacing`, `FallbackFrom` at -1 or 101:** refused with `pacingRefusal(pacingFallbackFromKey, "is -1, outside 0 to 100", "50")`. Correct.
- **`resolvePacing`, `FallbackFrom` at 0 or 100:** admitted. This matches the documented range [0, 100]. Correct.
- **`resolvePacing`, `fallback_from: .nan`:** yaml decodes it to NaN. `NaN < 0` and `NaN > 100` are both false, so the value is admitted. In `fallbackCapHolds`, `used >= NaN` is always false, so the cap never holds on a live reading. This is a defect; see finding 1.
- **`LoadConfig` with a machine file that lacks `fallback_from`:** configengine fills template keys missing from the merge, so the value resolves to 50, not 0. Correct.
- **Changed test rows `ARiseOfZeroUnderTheMinimum…` at 60 %:** with the `noRise` samples, `rated` stays false and 60 ≥ 50 keeps the cap. One active session admits; two active refuse with the exact text. The samples record 10 % while the reading is 60 % in the same reset. The rate comes from the samples alone, so the mismatch changes no result. Correct.

**Findings**

1. **LOW, design.** Location: `internal/shuttleengine/claudeengine/pacing.go`, the new `FallbackFrom` range check in `resolvePacing`. Summary: a `fallback_from` of NaN (yaml `.nan`) passes the `< 0 || > 100` check. After that, `reading.UsedPercentage >= pacing.fallbackFrom` is always false, so the fallback cap silently never holds on a live reading, which is a trust-boundary hole. Evidence: the diff hunk `if written.FallbackFrom < 0 || written.FallbackFrom > 100` (pacing.go, around line 100) and `forecast.go:241`. The existing `FiveHourTarget` check has the same gap. Fix: refuse a value that is not in range by writing the check as `!(written.FallbackFrom >= 0 && written.FallbackFrom <= 100)`.

Tool calls:
- `grep` of `rated` and `lacking` in `forecast.go`: my context did not show where `forecastAccount` sets `rated` or `lacking`, and I needed both to trace the `fallbackCapHolds` inputs.

I created no throwaway repositories.
