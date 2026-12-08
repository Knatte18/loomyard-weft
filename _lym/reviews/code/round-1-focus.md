---
round: 1
focus:
  - "The board entry's first idea against the diff: the change description says an expired five-hour window already reads as fresh and leaves `forecastAccount` and the `absent` status unchanged. Check that claim against `mergeUsage`, every other writer of the usage record and `forecastAccount`, including a record that first meets the account while no five-hour window runs, and settle whether anything the entry asks for is missing."
  - "The entry's requested test (an expired five-hour window, less weekly use, picked first): which of the new `TestOrderCandidates` rows or existing tests holds that behaviour?"
  - "`windowRoomScore` and `weeklySpendScore` in `pickorder.go`: over the ranges of reset lead, `claude.pacing.horizon` (including longer than the window), `five_hour_target`, measured session rate and weekly headroom, does the pick order accounts as the entry asks, and are the 'about 1' and 'like share' statements in the comments, `template.yaml` and the docs true?"
  - "A lacking five-hour window now goes through the general formula: check what its burn, session rate, horizon and recorded factor inputs are, and how its score compares with an account whose five-hour window is read."
  - "Changed expectations and fixtures in `accountverbs_test.go`, including the added account 2 usage in `TestClaude_SetAccount` and the new next pick in `TestClaude_AccountOverview`: does each test still check what its name states?"
  - "The change description's `Merge danger` call against the change in what the `claude.pacing.weights` values mean for a configuration that already sets them."
  - "Figures and root cause: check the `Root-Cause:` trailer and the numbers the commit message and change description quote against the code and the entry."
---
