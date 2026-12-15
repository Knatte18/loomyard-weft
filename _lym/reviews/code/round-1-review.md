---
verdict: APPROVED
---

No finding is kept.
The diff bumps `github.com/Knatte18/tenter` from v0.6.0 to v0.7.0 in `go.mod` and `go.sum`, and it does what the record's Change asks.

Each focus entry was driven:

- **go.mod and go.sum.** The new sums match `go mod download -json` for v0.7.0, whose origin is `refs/tags/v0.7.0` at feab708.
  The v0.6.0 lines are gone, and no other module line changed.
  In the tenter repository, 9dd6a60, 41db1b0 and d168f1d are all ancestors of feab708.
- **Policy parity claim.** `cli/testdata/lym-agent` is byte-identical in the module cache at v0.6.0 and v0.7.0.
  With comments stripped, `internal/tenting/agentpolicy/grants.yaml` matches tenter's v0.7.0 testdata line for line.
  The parity test at `internal/tenting/agentpolicy_test.go:29` reads that file from the required version.
- **Changed calls claim.** lym's uses of `tenter.*` and `tentercli.*` include none of `Rule`, `PathGrant`, `ReadOnlyPlan` or `FileIdentity`.
  No lym code or test names `approved/.lock` or `approved.lock`.
  lym's own `approval.lock` (`internal/lymdirs/dirs.go:306`) is a separate file.
- **Points 1 and 3.** The parity test and the two hub-shaped tented starts in `internal/tenting/agentpolicy_hub_linux_test.go` run against the required version.
  Whether they passed is the verify gate's to report, under the rubric's Do not flag list.
- **Point 2.** The change description's lock bullet names the move and says every tented machine moves together, which matches the record.
  The commit message names the move as well.

## Rejected

- Merge danger `two-way`: the approval store's record format is unchanged, and only the writers' lock moves.
  Reverting `go.mod` restores the old lock, so the rubric's one-way triggers do not apply.
- `internal/tenting/hostgitpolicy/grants.yaml` is checked against points 1 and 3 by reading only (affected-set lens note).
  The record's Change names only the agent policy's parity and escape tests, so this is outside the answer key's scope.
