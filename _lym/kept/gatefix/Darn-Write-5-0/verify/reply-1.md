Fixed `TestRegistry_NamesAndDefaults` (`contracts/specs/specs_test.go`):
its expected name list lacked `loom-run-calls-spec`, which the registry in `specs.go` holds since commit 5798a12d1.
The name is added at its registry position, and the fix is committed.

`lym gate test ./contracts/specs` and `lym gate test --gate darn-write` both pass.
No failure is left.
