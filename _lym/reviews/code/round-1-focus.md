---
round: 1
focus:
  - "forecast.go `fiveHourResetSinceRead`: does its reset test (`!ResetsAt.After(now)`, and a zero or missing `ResetsAt`) agree with how the forecast's own window reading decides a window has reset, so the cap lifts exactly when the forecast reads 0% used with the whole window left?"
  - "forecast.go `refusalUntil`: with the cap lifted, do the five-hour forecast and seven-day limit refusals still bind an unrated account, and does an account with no five-hour reading at all, or a reading still ahead of its reset, keep the cap?"
  - "Scope against the decision record's added entry: the diff must not make lym take a usage reading itself, and must change only the cap's lift; check no other admission path (reservation pick, ranking, `beam status` account lines) still applies the cap to a reset account."
  - "Docs and comments the diff touches (`doc.go`, `pacing.go`, `template.yaml`, `accountreserve.go`, `refusal` comment): do they state the same rule as the code, and does any other doc or spec that describes `fallback_cap` still say the old unconditional rule?"
  - "forecast_test.go: do the two new rows in `TestAccountForecast_Refusal` each pin behaviour no existing row covers, and does the lift row actually fail on the old code with `active: 4` above the cap? Check the test-economy bullet, including whether the no-reading row duplicates an existing row."
  - "Commit message `Root-Cause:` trailer: does it name the defect the diff removes in `refusalUntil`?"
---

Small change in one package; the weight is on the reset-boundary semantics and on whether the stated rule holds on every path that applies the cap.
