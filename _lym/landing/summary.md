# Remove the broker test's approval entry from the account's tenter store

`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` approves its hub's tenter policy through `lym tenter approve`.
That approval writes one entry into tenter's approval store under the account's home, `~/.local/state/tenter/approved`, and the test used to leave it there after every run.
Now the test's cleanup removes that entry.

## Design decisions

- **Cleanup in place of a store seam.**
  The preferred fix was a test seam that points tenter's approval store at a temporary directory.
  lym cannot add one without a change to tenter itself.
  Tenter's store overrides are unexported or under its `internal/` packages, and the store path comes from the password database's home with no environment variable,
  so that a tented process cannot point tenter at a store it writes.
  An environment variable in lym would open that redirect, so the test removes its own entry instead.
- **Entry path derived in the test.**
  Tenter names an entry directory by the hex SHA-256 of the config directory's path with its links resolved, and does not export that function.
  `approvalEntryPath` follows the same rule.
  The store's location beneath the home is one named constant, `brokerApprovalStoreBeneathHome`.
- **Removal registered before the approval runs**, so an approval that fails midway leaves no entry either.
  A failed removal fails the test and names the entry.
- **Out of scope:** the skip on a read-only home or a kernel without the Landlock ABI tenter needs is unchanged.
  The test still needs the real store, since only a change to tenter can move it.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
