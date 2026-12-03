---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/claudeengine/forecast.go#refusal
    summary: "An account whose seven-day reading is already at 100 % and that has no recorded usage-limit block is still admitted, and it can rank first: refusal checks only the five-hour window, so an idle five-hour window gives it a window_room of (95 - 0) / 5 = 19, while weekly_spend scores it only 0. The pick and dobby's admission then launch onto an exhausted account until a launched session hits the limit and SwitchAccount (accountswitch.go) records the block. The parent ruled this in scope as fixer work; the round-1 fixer left it with no disposition and the code is unchanged."
    fix: "Make choice (b) of the ruling. In accountForecast.refusal (forecast.go), after the five-hour check and before the fallback-cap check, add: `if week := f.window(sevenDayWindow); !week.lacking && week.used >= 100 { return fmt.Sprintf(\"%s is at its limit, %s%% used\", sevenDayWindow, percentText(week.used)) }`. It sits after the `!pacing.enabled` return, so with pacing off every unblocked account still admits, as the docs say. `used` already reads 0 for a window whose reset passed, so a reset week admits again. Update the refusal doc comment to say that a seven-day window at its limit refuses, while its forecast never does. In TestAccountForecast_Refusal (forecast_test.go) add one row: `{name: \"ASevenDayWindowAtItsLimitRefuses\", usage: windowsRecord(weekReset, week(100)), wantRefusal: \"seven_day is at its limit, 100% used\"}`. Update the matching sentences: docs/reference/claude-accounts.md's Admission paragraph (\"The seven-day window refuses no session\"), doc.go's \"the seven-day window refuses no session\", the five_hour_target comment in template.yaml, and the Admission paragraph of _lym/landing/summary.md, each to say that the seven-day forecast refuses no session but a seven-day window already at its limit does."
prior:
  - id: F1
    status: resolved
    answer: "rateOf now caps the rate taken in place of a quiet key at one point over that key's own active time, applied to every later key, which is the fixer's stated variant. The worked case from the focus, a build alone for 20 min rising 6 and a review alone for 40 min rising 0, gives the review min(6, 1.5) = 1.5. Row AQuietKeyTakesNoMoreThanOnePointOverItsOwnTimeFromABusyAccount pins that literal 1.5. In the concurrent case a key's share stays as it is. The rateOf doc comment, doc.go and claude-accounts.md state the cap."
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: The summary's Merge danger now reads `**Door:** one-way`.
  - id: F4
    status: resolved
    answer: "checkAccountLayers, which LoadConfig runs, warns once per file through warnRetiredPacingTarget, and AccountOverview adds the same text through retiredKeyWarningsOf. The way forward `lym config claude --layer machine --unset pacing.target` works: configcli calls configengine.Unset, which removes a key the template lacks (a retired key included) and runs no ValidateMachine. ValidateMachine admits the retired key because the spec classifies retiredPacingTargetKey as CategoryMachine."
  - id: F5
    status: resolved
    answer: The Tests section names both moved totals, 90 to 110 and 0 to -5.
---

### [MEDIUM] A seven-day window already at its limit still admits and can rank first

**Location:** `internal/shuttleengine/claudeengine/forecast.go#refusal`

**Issue:** `refusal` checks only `f.window(fiveHourWindow)` and then the fallback cap.
A seven-day reading of 100 % without a recorded block therefore admits.
In `orderCandidates`, `windowRoomScore` gives an idle five-hour window (95 − 0) / 5 = 19, and `weeklySpendScore` gives this account 0.
So the account ranks above an account with weekly headroom but some five-hour use.
Only a launched session that hits the limit, through `SwitchAccount`'s `recordBlocked`, takes it out of the order.
The round-1 finding F2 was ruled in scope by the parent as fixer work.
The fixer report gives it no disposition, and the round-2 changes leave `refusal` as it was.
The board entry's "the weekly forecast never refuses a session" is about a forecast.
A window already at its limit is the limit itself, which the entry's five-hour rule ("refused when it would bring the account to its … limit") treats as the thing to stay clear of.

## Focus notes

- rateOf: in the disjoint case the quiet key is capped at one point over its own active time (1.5 in the worked example). In the concurrent case each key rates at its own share. The account alone keeps the one-point floor. The rateOf doc comment, the package doc and the reference doc state this rule, and a row pins the 1.5 from a worked value. No finding.
- A seven-day window at 100 % with no block: carried as F1 above.
- Retired `claude.pacing.target`: the load path and the account overview both warn, and the `--unset pacing.target` way forward works against `configengine.Unset` in the machine layer. No finding.
- Change description: Door `one-way` matches the new machine key that an older binary's `ValidateMachine` refuses. Blast radius `claude` covers the account pick, admission and the claude config load. The Tests section names both moved totals. No finding.
