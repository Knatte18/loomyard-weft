Fixed: `internal/configreg` `TestLookup_GateCarriesTheOwnScopeReinterpretationAfterTheRetiredCopiesOne`.
The gate module registers `gate-rust-scoper-narrows-to-crates`, added by commit 142e62488, and the test's expected list did not hold it.
I appended it to the list in a new `fix:` commit; the comparison is still exact, so no check is loosened.

Left: nothing.

`lym gate test --gate darn-write` exits 0.
It skips `TestDeriveDiff_ReadsTheWorkspaceFromCargo` among its skips, because `cargo` is not on PATH on this machine.
