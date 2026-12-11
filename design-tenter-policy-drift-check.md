# Check that the tenter config lym writes matches tenter's lym-agent test data

`tenter-policy-drift-check` · Task · enhancement, shuttle · starting · Worktree-Create

Depends on: [`strand-identity-tent-check`](design-strand-identity-tent-check.md)

## Seen

tenter tests escapes against a copy of lym's agent grants, `cli/testdata/lym-agent/grants.yaml` in Knatte18/tenter.
If lym's `_tenter/` config changes and that copy does not, tenter's tests prove the wrong policy.

## Idea

A lym test compares the grants lym writes for an agent with tenter's lym-agent test data at the tenter version in `go.mod`, and fails on any difference.
A change to lym's grants then goes with a matching change in tenter.