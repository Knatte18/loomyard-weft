Fixed: the wrapped doc comment at `internal/loomcli/smoke_drivingsurface_test.go:118`.
The sentence about reservations filling the fallback cap broke mid-phrase across two lines.
It is now two sentences, one per line, each under 120 characters.

Left: nothing.

`lym gate test --gate darn-write` passed after the fix: tier1 2307 passed, 0 failed; tier0 guard 168 passed, 0 failed.
The fix is committed and the worktree is clean.
