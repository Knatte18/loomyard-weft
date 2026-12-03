Fixed:

- `internal/farmserve/update_integration_linux_test.go:189`, wrapped comment line: split the sentence into two, one per line.

Left: nothing.

Committed as `fix: break the update test's doc comment at its sentence boundary`.
`lym gate test --gate darn-write` ran after the edit and before the commit, and reported no failure.
