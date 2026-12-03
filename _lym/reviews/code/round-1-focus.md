---
round: 1
focus:
  - "forecast.go rateOf and measureRates: trace how a pair's rise is shared and how active time is summed, then settle whether the burn summed over active launches and reservations tracks the account's real rise. Cover mixes where some keys use their own sub-point share, others have zero rise and fall back to the whole account's rate, and some are under the minimum active time. Check both overcount and undercount, and whether the Root-Cause trailer names the defect the fix removes."
  - "Consumers of rateOf and its rated result (fallback cap, accountForecast.rated, reservations, pick factors, account views): settle whether any of them relied on the old floor or the old key fallback and now behaves differently from what the board entry asks."
  - "Removal of the seven-day window from admission: follow every path that decides or reports admission (pick order, ReserveAccount, dobby holds, account views, pacing off) and settle whether any still refuses or labels a refusal on the seven-day window or the retired target. Include what happens to an account whose seven-day window is exhausted or that lacks a five-hour window."
  - "five_hour_target and the retired claude.pacing.target: settle how a machine file that still sets the old key, or sets both, loads, how config show/set and the retired-key warnings treat it compared with the other retired keys, and whether any reference to the old key or field remains in code, stencils or docs."
  - "Whether five_hour_target at 95 with a forecast equal to the target admitting satisfies 'as close to the five-hour limit as it can without reaching it', including allowed values up to 100 and the window_room and weekly_spend factors now paced to it."
  - "Tests that existed at the review base and had seeded values or expected outputs moved (reservation, pick order, account verbs, refusal rows): settle whether each still checks what its name and doc comment state, and whether any limit was loosened without a Loosened-Check trailer."
  - "Docs, package doc, template comments and _lym/landing/summary.md: check each claim and figure against the code, including quoted rates, the Tests section, and the Merge danger door and blast radius."
---

Seed focus for round 1, drawn from the board entry in the decision record and the diff over the review range.
