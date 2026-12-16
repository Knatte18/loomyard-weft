Fixed: the vet failure in `internal/tendercli/cli_test.go`, where `PausePair` was called without its `reason` argument.
The test now passes a reason and also asserts that the pause entry carries it.
The fix is committed, and `lym gate test --gate darn-write` exits 0.

Left: nothing.
