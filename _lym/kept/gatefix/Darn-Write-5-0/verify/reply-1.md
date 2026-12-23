Fixed: `TestCheckedCallInvariant_RawSitesMarkedAndPinned` flagged `internal/landingshed/finalize.go`.
The hit was a false positive: `fixer.run(` contains the raw token `r.run(` but runs no git.
I renamed the local variable to `fixerLoop`; behaviour is unchanged, and the guard and its pinned counts are untouched.
The fix is committed as a `fix:` commit.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass after the fix.

Left: nothing from the report.
The `darn-write` run notes that it did not run `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` in `cmd/lym`; the report does not list it, and I did not run it.
