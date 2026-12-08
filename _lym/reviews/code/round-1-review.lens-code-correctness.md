```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each function and branch the diff changes on concrete inputs and judge the result.

**Per function and branch, the case run, and the verdict**

- **`windowRoomScore`, lacking five-hour window** (`pickorder.go:92-100`). The removed `if five.lacking` branch no longer returns 0.
  - The case is account 1's live record, which holds only `seven_day` at 79%, with its samples also lacking `five_hour`.
  - `measureRates` skips every pair (`forecast.go:88`), so the rate is 0 and the burn is 0.
  - `used` is 0 and `resetsIn` is 5h, so `horizon` is min(5h, 1h) = 1h.
  - The score is 95/95 × 1/1 = 1. Correct.
- **`windowRoomScore`, read window near its reset.** The case is 40% used, resetting in 30m, with the default 1h horizon.
  - The score is 55/95 × 1/0.5 = 1.158, which matches the test's `1.16`. Correct.
- **`windowRoomScore`, over-target window.** The case is 100% used, resetting in 1h.
  - The score is (95−100)/95 = −0.0526, which renders as `-0.05` and matches `TestClaude_ShowAccounts`. The refusing order keeps the old ratios. Correct.
- **`windowRoomScore`, zero and boundary inputs.**
  - `fiveHourTarget` cannot be 0, because `resolvePacing` refuses ≤0.
  - `pacing.horizon` cannot be 0, because it must be a positive duration.
  - With `resetsIn` → 0, `hours` is floored at 1m and the result stays finite.
  - No division by zero is reachable. Correct.
- **`windowRoomScore`, `claude.pacing.horizon` longer than the five-hour window.** The case is a 10h horizon with an unused window: `resetsIn` is 5h, so `five.horizon` is min(5h, 10h) = 5h.
  - The score is 1 × 10/5 = 2.
  - A lacking window also scores 2, since its `resetsIn` is the window length.
  - Wrong against the stated contract, see finding 1.
- **`windowRoomScore`, horizon shorter than 1h.** The case is a 30m horizon with an unused window: 1 × 0.5/0.5 = 1. Correct.
- **`weeklySpendScore`, new `evenPace` divisor** (`pickorder.go:83-84`).
  - Week 79% used, reset in 29h: 21/29/(100/168) = 1.217. Week 87%, reset in 32h: 0.6825. Both correct.
  - Fresh or passed-reset week (0%, 168h): 1. Correct.
  - Week 20% used, reset in 1h: 134.4, which matches the test. Correct.
  - Reset within 1m: floored by `minimumResetLead`, so the result is finite.
  - The lacking-week branch is unchanged and returns 0.
- **`orderCandidates`, two new rows.** Totals are computed with a zero session rate and no samples.
  - Lacking-window row: account 1 totals 2.217 and account 2 totals 0.6825 + 0.989 = 1.672, so the order is [1, 2]. Correct.
  - 20%-versus-1% row: account 1 totals 1.217 + 0.789 = 2.006 and account 2 totals 1.672, so the order is [1, 2]. Correct.
- **Changed expectations in `accountverbs_test.go`.**
  - `TestClaude_SetAccount`'s new row: account 1 totals 5/1/0.595 + 1 = 9.4 and account 2 totals 90/1/0.595 + 1 = 152.2, so B is picked. Correct.
  - `TestClaude_AccountOverview`: 135.4 and 1.16 both recompute. Correct.
- **Ledger inputs map.** A lacking window now records an inputs map instead of `nil`. The JSON field is `omitempty` and records are read tolerantly. Correct.
- **Error paths.** No changed function makes a fallible call, so no error path was added or changed.

**Findings**

1. **LOW, design**: `internal/shuttleengine/claudeengine/pickorder.go:97`.
   - **Summary:** `windowRoomScore` normalises by the raw `pacing.horizon`, which is not capped at the five-hour window's length. With `claude.pacing.horizon` above 5h, every unused or lacking five-hour window scores horizon/5h instead of 1. A 10h horizon gives 2, so `window_room` takes more than a like share of the total.
   - **Wrong text:** two places state the contract without conditions and are false in that case:
     - `doc.go:179`: "so an unused window scores 1".
     - `template.yaml`'s `window_room` comment: "an unused window, or one the account's plan lacks, scores 1".
   - **Evidence:**
     - `forecast.go:199` caps `horizon` at `resetsIn`.
     - `forecast.go:191` gives a lacking window the full length as `resetsIn`.
     - `pacing.go` sets no upper bound on the horizon.
   - **Fix:** normalise by `min(pacing.horizon, statusLineWindowLengths[fiveHourWindow])`.

Tool calls:
- Read `forecast.go` lines 30-121 (`measureRates` and `rateOf`). My context had only `forecast.go` from line 120, so I lacked the rate a lacking window gets.
