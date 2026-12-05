# Gate fixer reply

All listed failures are fixed.
`lym gate test --gate darn-write` exits 0 on the committed tree, and `lym loom lint-comments --base 3bef79e21fd16e28b5c92c015c4ccb190dd92153` passes.

## Fixed

- `internal/farmserve` `TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun` and
  `TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen`
  (commit `3825caaca`).
  Product fault: a start with no `-slots` flag sent the machine's default count in its handoff,
  so a running server offering another count drained instead of joining the pairing.
  The new `farmserve.Options.NamedSlots` holds the count the start named, `cmd/lymfarm` sets it, and the handoff sends it.
- `internal/gatecli` `TestFarmFlowsOnOneLiveFarm/FallsBackAndRerunsLocally/a_farm_run_over_the_package_budget_whose_re-run_the_farm_refuses,_re-run_on_this_machine_within_it`
  (commit `241e36ad1`).
  Fixture fault: its fake `go test -json` output reported a passing package with no test run, which fails a run as an empty tier.
  The fixture now reports the `run` and `pass` events of `TestPasses`; no assertion changed.

## Left

None.
