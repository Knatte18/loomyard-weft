# Require tenter v0.7.0, the release that hardens a start's confinement

`go.mod` now requires `github.com/Knatte18/tenter` v0.7.0 instead of v0.6.0.
`go.sum` drops the v0.6.0 sums, since no module requires that version any more.
No lym code changes.

## What v0.7.0 changes for lym

- A grant that reaches the approval store's lock file now refuses the start with exit 125, on any access.
  That includes a read grant on the home directory.
- The store's lock moves from `approved/.lock` to `approved.lock` beside the store.
  A lym built with tenter v0.6.0 and one built with v0.7.0 therefore do not exclude each other's approval writes,
  so every tented machine should move to the new lym build together.
- A grant whose path goes through a link inside a directory that a write or socket grant covers is refused.
- The Go API only adds things:
  `Rule` and `PathGrant` gain fields, `FileIdentity` is exported and `ReadOnlyPlan` gains `SkippedByType`.
  lym calls none of the functions whose contract changed, and the affected packages build unchanged.

## Design decisions

- `internal/tenting/agentpolicy/grants.yaml` is left as it is.
  tenter's `cli/testdata/lym-agent/grants.yaml` is byte-identical at v0.6.0 and v0.7.0.
  The parity test reads that file from the required module version.
  Under v0.7.0 it still finds that lym's policy parses to the same policy.
  The two files differ only in comments, which the parity test ignores on purpose.
- The first and third refusals are confirmed by tests, not by reading the policy.
  The `TestAgentPolicy` tests in `internal/tenting` pass against v0.7.0.
  These include the two tests that start a real tented process under lym's shipped policy in a hub-shaped fixture on a Landlock kernel.
  A start that hit either new refusal would exit 125 and fail them.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
