---
round: 1
focus:
  - "forecast.go rate attribution: does the rise between two samples count only when both hold an active launch, split equally among launches active at the later sample, with the one-point-over-active-time floor and the key fallback (kind and model, kind, account) at the 15-minute minimum?"
  - "forecast.go and accountadmit.go window handling: a passed reset reads fresh, an unreported window never binds, the horizon is the hours to reset capped at five, open reservations enter the burn, and the fallback cap of 2 applies only to an account with no rated key."
  - "pacing.go and config.go: are claude.pacing.enabled, target and rate_span classified Machine keys with defaults 85 and 1h, and does a rate_span over the pruning age refuse at load with a refusal naming the key, the limit and a way forward?"
  - "pickorder.go: is the pick one algorithm over named factors that counts numbered accounts, never letters, so two letters mapping to one number count once; do the weights and thresholds read from claude.pacing keys, and does each pick write a ledger record that --explain prints newest first and the ledger prunes at the pruning age?"
  - "sessionledger.go and accountkeeper.go: reservation record fields {id, account, kind, model, time, 10-minute lapse}, renewal, lapse and release at first stamp; check locking through internal/lock and tolerant JSON reads through internal/state."
  - "overviewaccounts.go, beamcli and claudecli: does each account show letter and number, each window's use, reset, reading age and forecast, an absent window named, a stale reading marked, and a usage-limit block named, with these views reaching the engine only through shuttleengine's account capability?"
  - "docs/reference/claude-accounts.md and the README Settings rows: do the per-account rows read the machine-wide store and name accounts by letter and number, and does any added prose name the tooling that wrote the change?"
  - "Tests: check accountpick_test.go, forecast_test.go, pickorder_test.go and overviewaccounts_test.go against the acceptance criteria's worked figures for independent literal values and for duplicated coverage, and look for a critical behavior with no covering test."
---

Seed focus from the decision record's D8, D15 and the operator additions on the pick algorithm and its explain output.
