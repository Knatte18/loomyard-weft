---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: docs/reference/claude-accounts.md:147
    summary: The docs and change description say a window spent early costs at most sessions waiting near its end, and that admission runs the account as near its limit as it can without reaching it, but a one-hour horizon bounds only the next hour's burn, so admitted sessions can take the window to its limit hours before its reset.
    fix: "In docs/reference/claude-accounts.md, replace line 136 (\"The target sits close to the limit, so admission runs the account as near its five-hour limit as it can without reaching it.\") with a sentence saying the target sits close to the limit and bounds the forecast over the horizon only, so sessions admitted early keep burning past it and can take the window to its limit before the reset. Replace line 147 (\"while a window spent early costs at most sessions that wait for its reset near its end.\") with \"while a window spent early can reach its limit before its reset, and its running sessions then meet the usage limit described under At a usage limit.\" In _lym/landing/summary.md, change the opening paragraph's \"while room spent early costs at most sessions that wait for the reset near the window's end\" the same way. Leave the code as it is."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:31
    summary: "The change description says window_room scores grow up to fivefold relative to weekly_spend and that window_room already outweighed weekly_spend in typical readings, with no figures; the bound is wrong, since the forecast in the numerator also shrinks with the horizon."
    fix: "In _lym/landing/summary.md, replace the Design decisions bullet that begins \"The `window_room` pick factor divides by the horizon\" with one carrying figures from the current code (pickorder.go windowRoomScore, (five_hour_target - forecast with the session) / max(horizon, 1m)): at 50 % used, four hours to the reset and 8 points an hour, one session scores (95 - 82) / 4 = 3.25 with a 5h horizon and (95 - 58) / 1 = 37 with 1h, more than elevenfold, while weekly_spend reads no horizon and is unchanged. Drop \"up to fivefold\" and \"It already outweighed `weekly_spend` in typical readings\" unless a figure for weekly_spend from the current code backs the latter. Keep \"an account that admits still ranks above one that refuses\"."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:33
    summary: The change description says the seven-day window's forecast orders accounts, but no pick factor reads it; weeklySpendScore reads the week's used share and time to reset only.
    fix: "In _lym/landing/summary.md, change the bullet \"The seven-day window's forecast also reaches only the horizon; it orders accounts and refuses no session short of its limit.\" to \"The seven-day window's forecast also reaches only the horizon; it is shown in the account views, orders nothing and refuses no session short of its limit.\""
---

### [MEDIUM] Docs claim an early-spent window cannot reach its limit before its end

**Location:** `docs/reference/claude-accounts.md:147`, with `docs/reference/claude-accounts.md:136` and the opening paragraph of `_lym/landing/summary.md`.

**Issue:** Admission checks `used + (burn + session) × min(resetsIn, horizon)` against the target (`forecast.go:144`, `forecast.go:186`, `forecast.go:243-250`).
With a one-hour horizon this bounds the next hour's burn only, and admitted sessions keep burning after that hour.
With the doc's own figures, 50 % used, four hours to the reset and 8 points an hour, five sessions are admitted at a forecast of 90 %;
their 40 points an hour reach 100 % about 1h15m later, with about 2h45m left to the reset, and every running session then meets the usage limit.
The new line 147 says spending early "costs at most sessions that wait for its reset near its end",
and the unchanged line 136 says admission runs the account "as near its five-hour limit as it can without reaching it"; the change makes both untrue.
The behaviour itself is what the board entry asks for, so only the text is at fault.
Raised by the code-correctness and code-affected-set lenses as the same defect and merged here.

### [LOW] The window_room scale claim in the change description is wrong and has no figures

**Location:** `_lym/landing/summary.md:31`

**Issue:** `windowRoomScore` divides `five_hour_target − forecast` by the horizon (`pickorder.go:93`).
Shortening the horizon also lowers the forecast in the numerator, so the score grows by more than the horizon ratio: from 3.25 to 37 in the doc's own example.
"Up to fivefold" understates that, and "already outweighed `weekly_spend` in typical readings" is a comparison with no figure from the current code.

### [LOW] The change description says the seven-day forecast orders accounts

**Location:** `_lym/landing/summary.md:33`

**Issue:** `weeklySpendScore` reads `week.used` and `week.resetsIn` only (`pickorder.go:68-80`), and `windowRoomScore` reads the five-hour window.
No factor reads the seven-day forecast, which only refuses at the limit through `weekSpent` and shows in the account views.

## Rejected

- Blast radius `claudeengine` too narrow: the change is a default inside claudeengine's admission and pick, which dobby and launch waits consume through its exported verbs; a wrong value breaks claudeengine's judgment, and the one-word line names it.
- Door `two-way`: only a shipped default changes, with no record format, reinterpretation, deleted data or outward push, so a revert restores the old behaviour.
- Stopgap-key removal missing from the diff: the entry orders it once the change lands, it is machine configuration outside the repository, and the change description defers it to after the merge.
- `ASevenDayForecastOverEveryTargetRefusesNothing` input moved from 90 to 94: the row keeps an exact forecast of 98, above the 95 target, and still asserts no refusal, so no check is loosened.
