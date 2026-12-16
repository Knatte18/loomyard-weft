# Verify fix 4

The one failure is fixed, and nothing is left.

## Fixed: `internal/tenting.TestAgentPolicy_MatchesTenterLymAgentTestData`

**Cause.**
Card 9 added the read-only grant `lym-state-peers` to `internal/tenting/agentpolicy/grants.yaml`, as the plan intends.
The tenter version `go.mod` required did not hold that grant in its lym-agent test data.

**Fix.**
It follows the decision record's two entries added after Discussion on 2026-12-16:

1. `516a6feeb` merges `origin/main`, without conflicts.
   It brings tenter v0.8.0 and the policy and code that keep the real login outside the session.
2. `dc4042d7a` requires tenter v0.9.0 in `go.mod` and `go.sum`, after `go mod tidy`.
   That release holds the `lym-state-peers` grant.

Outside comments, the two policy files are now identical.
No test, policy or pattern entry was edited by hand, and no check was loosened.

## Checked

- `lym gate test --tier 1 ./internal/tenting` passes, the failing test's package.
- `lym gate test`, at tier0, passes for `cmd/lym`, `configreg`, `gatecli`, `gateslot`, `lymdirs`, `shuttleengine`,
  `shuttleengine/claudeengine`, `tenting` and `tenternetdoc`.
  These include the Go packages that both main and this branch changed.

## Not checked

- Tier1 of every package but `internal/tenting` was not run after the merge, so the next verify is its first run on the merged code.

## For the operator

A hub's approved `_tenter/grants.yaml` needs the new shipped policy and `lym tenter approve`, run from a host shell,
before its tented gate calls can read the peer record.
The merge also brings the `login_file` placeholder, which that same copy takes in.
