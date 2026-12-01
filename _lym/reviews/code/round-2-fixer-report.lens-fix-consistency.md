```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set.

**MEDIUM**. `_lym/landing/summary.md`, Tests → tier0 bullet "the held-lock and cause readers over every recorded `apt-get` answer", against the edited Recordings bullet.
The change adds `simulate-missing` to the recorded answers the summary lists, but the tier0 reader test does not cover it, so "every recorded `apt-get` answer" is false.
Evidence: the `TestAptReaders` table in `internal/farmserve/provision_test.go:124-130` has only `update`, `held-update`, `held-install` and `install`.
The only reader use of `simulate-missing` is the tier1 contract test, through `aptCause(recorded)`.
The claim was already untrue after `b8bde4fc5` added the recording. The edit now puts the two bullets side by side. Either add a `simulate-missing` row to the table or narrow the bullet.

No other disagreement found:
- The rename to `TestAptGetContract` leaves no reference to the old name outside the review and run records, going by the parent's earlier grep.
- The `connection.go` comments agree with the drain loop.
- `doc.go`'s arrival-order and apt statements still hold.

Throwaway repositories created: none.

Tool calls:
1. One `grep` over `internal/farmserve/provision_test.go`, `docs`, `doc.go` and `export_test.go`: my context held neither the reader test's table nor any twin of the contract-test wording.
