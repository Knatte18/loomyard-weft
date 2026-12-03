---
round: 2
focus:
  - "In `refusalUntil` (internal/shuttleengine/claudeengine/forecast.go), for each refusing check, including a five-hour window never read or whose reading's reset has passed: is the returned blocked-until time the end of the refusal the printed reason names, or zero when no known reset ends it? Compare with how `forecastAccount` in the same file decides a reading is live."
  - "Do the texts describing the blocked-until line of `lym claude account show` match what the code returns in every case, the zero time included: the doc comment on `refusalUntil`, the comments and help text in the claudecli account verbs, docs/reference/claude-accounts.md, and the case list in _lym/landing/summary.md?"
---
