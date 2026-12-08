```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the board entry's goal points and checked each goal point for a change that builds it.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the three goal points under `## Goal`:
- **G1:** tell a window the plan lacks from an expired or unread one. Only a window the account never reported is lacking, and `lym beam status` shows an expired one as unused, not `absent`.
- **G2:** scale the two factors so the default weights give weekly spend a real share. Change the default weights if needed, and document it in the account pick part of `docs/overview.md`.
- **G3:** one test where A, with an expired five-hour window and less weekly use than B, is picked ahead of B.

**Per change:**
- **C1.** `windowRoomScore` (`pickorder.go:92-100`) drops the `lacking → 0` branch, so a five-hour window the plan lacks scores as an unused one. This traces to G1's stated purpose and the entry's first cause ("windowRoomScore … scores it 0 … when it is a window with its full room left"). C1 is needed for the observed case: with the new scaling alone, A totals about 1.217 and B about 1.67, so B would still win.
- **C2.** Both factors are rescaled to an even reference: `weeklySpendScore` (`pickorder.go:83-84`) and `windowRoomScore` (`pickorder.go:97`). This traces to G2. The weights stay at 1, which G2 allows.
- **C3.** Docs and comments follow the new scales: `docs/overview.md` +3 lines, `docs/reference/claude-accounts.md`, `doc.go:174-181`, the `template.yaml` weights comments and the `pickFactor.score` comment. G2 names the overview doc; the rest are forced by C2.
- **C4.** The `TestOrderCandidates` row `AnAccountWhosePlanReportsNoFiveHourWindowWithLessWeeklyUseRanksFirst` traces to G3, but see finding 1: it pins a lacking window, not an expired one.
- **C5.** The `TestOrderCandidates` row `MoreWeeklyHeadroomPerHourOutweighsALittleLessFiveHourRoom` traces to G2's "of two accounts both with room in their five-hour windows, the one with more weekly headroom per hour to its reset wins".
- **C6.** In `TestClaude_SetAccount`, account 2 gains `seven(10)`. This is forced by C2. Under the new scale, account 1's 5% headroom an hour before its reset scores about 8.4 on `weekly_spend`, beating a recordless account 2 at about 2. The added fixture keeps the row's subject, auto resolving to B.
- **C7.** The expected next pick and reason in `TestClaude_AccountOverview`, and the last line in `TestClaude_ShowAccounts`, change. Both are forced by C2.

No change traces to nothing.

**Per decision:**
- **G1:** no change. The base already does it:
  - `forecastAccount` (`forecast.go:193-198`) reads an expired reading as fresh, 0% used with its full length.
  - `mergeUsage` (`accountstore.go:116-135`) never drops a stored window.
  - `forecast_test.go:208` (`AReadingWhoseResetPassedReadsFresh`) pins that.

  The observed A had never reported a five-hour window. Its usage record `~/.local/state/lym/claude-accounts/usage/1.json` and its day of samples in `samples/1.json` hold only `seven_day`, so under G1's own rule it is lacking, and `absent` is correct. No finding.
- **G2:** C2, C3, C5, and the forced C6 and C7.
- **G3:** C4 in part. See finding 1.

**Findings:**

1. **LOW, scope.**
   - **Location:** `internal/shuttleengine/claudeengine/pickorder_test.go:67-71`
   - **Summary:** G3 asks for a pick-order test of A with an *expired* five-hour reading and less weekly use, picked ahead of B. The added row gives A no five-hour reading at all, a lacking window. No row in `TestOrderCandidates` pins an account with an expired five-hour reading ranking first. The `windowsRecord(..., {sevenDayWindow: 79})` fixture shows this.
   - **Evidence:** `pickorder_test.go:69` (the fixture holds no five-hour reading); the board entry's G3 under `decision-record.md:36`; `forecast_test.go:208`, which pins expired→fresh only at the forecast, not in the pick order. `_lym/landing/summary.md` (lines 30-36) explains the reinterpretation as the writer's own finding, not a recorded parent correction.
   - **Fix:** add one row to `TestOrderCandidates` with A holding an expired five-hour reading (`ResetsAt` in the past) and 79% of its week used, against B at 1% and 87%, wanting `[1, 2]`. Keep the lacking-window row, which pins the observed case.

Tool calls:
1. `grep` over `forecast_test.go`, `pickorder_test.go` and `accountadmit_test.go` for tests of a reading whose reset passed. My context lacked whether any existing test covers an expired five-hour reading.

Throwaway repositories created: none.
