---
round: 1
focus:
  - "`accountForecast.refusalUntil` in forecast.go, five-hour branch: settle what time it returns when the refusing five-hour window has no live reading (never read, or its reading's reset passed, so `resetsIn` is the whole window length) yet burn plus the session's rate forecasts over the target, and whether that time is the reset of a window as the board entry asks."
  - "`refusalUntil` when more than one check would refuse at once (usage-limit block, five-hour forecast, spent week, fallback cap): settle whether the single time reported is a correct 'blocked until' for the printed refusal, and whether the doc comments on `refusalUntil`, `ShowAccounts` and doc.go describe each case as the code behaves."
  - "Other consumers of the stored `BlockedUntil` outside `ShowAccounts` (accountadmit.go, pickorder.go, accountrenew.go, the overview and board views): settle whether any of them can still show or order by a passed or unrelated block in a way the board entry's idea covers."
  - "The new `refusingTests` rows in accountverbs_test.go: settle whether they would catch a break of the reported time for each refusing path that matters, and whether they fit the rubric's test-economy rules."
  - "`_lym/landing/summary.md` and the commit's `Root-Cause:` trailer: check each claim against the diff and code, including the list of cases and the `## Merge danger` door and blast radius."
---

Seed pass: the entries name where round 1 should look, and no finding has been judged yet.
