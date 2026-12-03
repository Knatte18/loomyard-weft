---
round: 3
focus:
  - "internal/shuttleengine/claudeengine/forecast.go, accountForecast.refusal, and its callers in the account pick and dobby's admission: does an account whose seven-day reading is at or above 100 % with no recorded usage-limit block get refused when pacing is enabled, while a seven-day forecast alone refuses no session, a window whose reset has passed admits again, and pacing off still admits every unblocked account?"
  - "internal/shuttleengine/claudeengine, the pick order over candidates (orderCandidates, windowRoomScore, weeklySpendScore): where does an account with a spent seven-day window rank against admitting accounts and against other refusing accounts, and do the callers that take the first candidate behave correctly when every account refuses?"
  - "The refusal and pick-order comments and the reservation's admission comment in internal/shuttleengine/claudeengine, that package's doc.go, the five_hour_target comment in its template.yaml, the Admission paragraph of docs/reference/claude-accounts.md and that of _lym/landing/summary.md: does each state the seven-day admission rule the code implements?"
---

The seven-day admission rule is the one gating item still open, so the next review should settle it on the current diff.
