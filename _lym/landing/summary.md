# Keep the broker test's approval out of the account's tenter store

`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` approves its hub's tenter policy through `lym tenter approve`.
That approval wrote an entry into tenter's approval store under the account's home, `~/.local/state/tenter/approved`,
and the test left it there after every run.
The test now keeps its approvals in a directory of its own under `/var/tmp`, which its cleanup removes.
It no longer skips when the account's store cannot be written.
Only test code changes.

Closes #450

## Design decisions

- **A linker stamp is the store seam.**
  The test builds `lym` with `-X` stamps on tenter's two test overrides of the approval store.
  The seam adds no flag or environment variable to `lym`, so it gives a tented process no way to redirect the store.
- **The stamp is checked after the approval.**
  `-X` on a name that matches no variable builds without an error, so the test fails when the stamped store is absent.
  A tenter upgrade that renames the override `tenter approve` reads would therefore fail the test,
  but only after that run had written one entry into the account's store.
- **`lym` is built before the test moves `HOME`.**
  A build under the new home would fill a module cache whose read-only directories the cleanup cannot delete.

## To check by hand

- **The store seam, in `newBrokerHub` in `internal/creelcli/smoke_broker_test.go`.**
  Check that both stamped paths name tenter's overrides at the version `go.mod` pins.
- **The check of the written approval, in `approveTenter` in the same file.**
  After the approval the test checks that the stamped store directory exists, not which entry it holds.
- **The smoke test on a kernel with the Landlock ABI tenter needs.**
  It skips on a kernel without it, so a skipped run verifies none of this.
- Entries that earlier runs left in the account's store stay there.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
