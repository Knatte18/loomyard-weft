```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour, find the test that pins it, and look for narrow, redundant or tautological tests.

**Critical behaviours and the tests that pin them**
- Rate per key, with the 1-point floor, the kind+model → kind → account fallback, the minimum active time, and skipping pairs that lack an active launch, cross a reset or fall outside the span: `TestMeasureRates` (forecast_test.go). Pinned.
- Admission at 82 % and 114 %, an open reservation in the burn, a lapsed reservation, the seven-day horizon at 60 % and 70 %, a passed reset reading fresh, an unreported window never binding, the fallback cap (2 admit, the 3rd refused), 95 % with no rate refused, pacing off, a block refusing whatever the pacing: `TestAccountForecast_Refusal` (forecast_test.go). Pinned.
- Candidate order (admitting before refusing, total, lost weekly quota, blocked last by block end, pacing-off room, tie to the lower number): `TestOrderCandidates` (pickorder_test.go). I worked the lost-quota row by hand: account 1 scores 0.85 and account 2 scores 3. Without the lost-quota cap the order would be [1, 2], so the row discriminates. Pinned.
- Taking from the order (login, exclude, blocked, fallback): `TestPickAccount` (accountpick_test.go). Pinned.
- Rate span over the pruning age refused at load, naming the key and limit: the `pacingRows` in `TestLoadConfig` (config_test.go). Pinned.
- A reservation written and then dropped at its launch's first stamp: `AReservationHoldsUntilItsLaunchsFirstStamp` (sessionledger_test.go:137–153). Pinned. A reversed prune predicate would also fail its `len == 1` check.
- A pick record written to the ledger with the chosen candidate marked: `TestClaude_PickAccount_RecordsThePick` (pickorder_test.go). Pinned, but see finding 1.
- Overview block (letter and number, absent, stale, block): `TestAccountLines` (overviewaccounts_test.go) and `TestClaude_AccountOverview` (accountverbs_test.go). Pinned.
- `Prepare` and `OpenLaunch` reserving under the launch's session id: no test (claudeengine.go:242, command.go:508). A break would mis-rank accounts for up to ten minutes; it loses no data and corrupts no record, so it is not critical. No finding.
- README account rows (boardengine `accountUsageText`): read only by humans, so no test is expected. No finding.

**Findings**

1. LOW · design · `internal/shuttleengine/claudeengine/pickorder_test.go:131` — the factor-name assertion is tautological. `TestClaude_PickAccount_RecordsThePick` takes its expected names from `pickFactorNames()`, which reads the same `pickFactors` slice the code under test records from. A factor dropped from or renamed in `pickFactors` changes both sides and the test still passes. The fix is to assert the literal `[]string{"weekly_spend", "window_room"}`. Evidence: diff piece 011, lines 457–463.

No narrow-test redundancy finding. Each row in the new tables covers a distinct case, and the old expiring-quota rows were removed along with the code they tested.

Tool calls:
- One grep of `claudeengine/*_test.go` for `Reservations` and `reserveLaunch`, plus the `statusLineLaunch` id wiring in claudeengine.go and command.go. My context did not show whether any test reaches the reservation wiring in `Prepare` or `OpenLaunch`, nor which id the status line stamps.

I created no throwaway repository.
