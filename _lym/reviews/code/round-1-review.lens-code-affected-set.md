```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads, calls or describes it, and report anything the diff leaves wrong.

**What each change touches, and whether it is covered**

- **`claude.pacing.horizon` default goes from `5h` to `1h`** (`pacing.go:82`, `template.yaml:28`):
  - `forecastAccount` uses it to set each window's horizon (`forecast.go:186`). The value is read through `refusalUntil` (admission), `AdmitAccount`, `ReserveLaunchRoom`, and the forecast display in `accountverbs.go:269` and `accountadmit.go:93`. Covered: the logic is unchanged and the display text says "at its horizon" without naming a length.
  - `windowRoomScore` divides by the horizon (`pickorder.go:93`). Covered: the doc lines `doc.go:158`, `claude-accounts.md:207` and `template.yaml:31` all say "over the horizon", which stays true.
  - The display types `accountkeeper.go:276`, `beammodes.go:110` and the help text `claudecli/cli.go:236` describe the forecast generically. Covered.
  - Tests:
    - `config_test.go:82` is updated. Covered.
    - The `forecast_test.go` rows are updated. Covered.
    - `accountverbs_test.go:271/284/431/446` and `accountreserve_test.go:83` are left alone. Their windows reset within an hour, or the window is at its limit, so the horizon cap never applies. Covered.
    - `pickorder_test.go` rows: both accounts in each row have the same five-hour inputs, or the row has no burn, so the order does not change. Covered.
  - Docs:
    - The forecast paragraph in `docs/reference/claude-accounts.md` is rewritten. Covered.
    - `docs/overview.md:531` gets a new line. Covered.
    - The package doc in `doc.go:141-142`. Covered.
    - The sentence at `docs/reference/claude-accounts.md:136` is not updated. **Not covered** (finding 1).
  - Rule documents: `PATTERN.md` has no entry about pacing, no `pattern/` background file and no stencil names `claude.pacing`, and the directive declares no PATTERN changes. Covered (nothing to update).
  - Key-name rule (`PATTERN-config-key-names`): the docs write `claude.pacing.horizon` in full. The new comments in `pacing.go` and `doc.go` talk about "the horizon" but never name the key. Covered.
  - Config layers (`PATTERN-config-layers`): only the default value changes, not its meaning, so no reinterpretation has to ship with it. Covered.
- **Commit messages**: the one commit, `b3a5c0e8a`, has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Covered.

**Findings**

1. **MEDIUM, consistency.** `docs/reference/claude-accounts.md:136`: the untouched sentence "The target sits close to the limit, so admission runs the account as near its five-hour limit as it can without reaching it" is no longer true with a one-hour horizon. Admission now only checks that the next hour's burn stays under the target. Sessions already admitted keep burning past that hour, so the window can reach its limit long before its reset.
   - Example from the diff's own figures: 50 % used, five sessions at 8 points an hour each, so 40 points an hour. The window is admitted at 90 % forecast, then reaches 100 % about 1h15m later, with almost three hours still left before the reset.
   - Evidence: `forecast.go:144`, where the forecast is `used + (burn+extra)*horizon`, and `forecast.go:186`, where the horizon is `min(resetsIn, pacing.horizon)`.
   - Fix: reword the sentence so it says admission keeps only the coming horizon's burn under the target, and that the window can still reach its limit before the reset.

Outside this lens, for the handler: `_lym/landing/summary.md` says the seven-day forecast "orders accounts". It does not: `weeklySpendScore` reads `week.used` and `week.resetsIn`, never the seven-day forecast (`pickorder.go:68-80`).

**Tool calls**
1. Searched for other readers and tests of the horizon and the pick figures, which the manifest did not list.
2. Read the figures in `accountverbs_test.go` and the rows in `pickorder_test.go`, to check whether any expected value depends on the horizon.
3. Read the inputs of the `pickorder_test.go` rows, and searched stencils and pattern files; my context did not have these test rows.
4. Searched the rule documents and stencils that name `claude.pacing` keys, and checked whether `PATTERN.md` and `pattern/` exist.

I created no throwaway repository.
