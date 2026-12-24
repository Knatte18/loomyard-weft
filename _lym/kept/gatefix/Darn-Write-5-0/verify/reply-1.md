Fixed both listed failures in one `fix:` commit.
The changes are to tests only, which still expected behaviour that earlier commits changed on purpose.

- `TestLeaseOfAFarmOfAnotherProtocolIsRefused`: the refusal's way forward was reworded in `c07133dce` or `29cd6dc2f` and names `lym peer list`, so the test expects that instead of `lym peer start`.
- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot/PeerSetupScript`: `29cd6dc2f` raised the setup revision to 5 and dropped the boot id from the record, so the test expects `revision=5` and the record line without `$boot`.

`lym gate test --gate darn-write` then reported no failed test.
Left: none.

That run noted it does not run some added or edited tests in `cmd/lym` (tier 0) and `internal/gatecli` (tier 1).
They are not among the listed failures, and I did not run them.
