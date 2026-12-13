# Name the creel exception in the hub-write refusal and the overview

The sandbox permit does not cover a write of a hub's `creel` config,
but the refusal of such a write could still suggest listing the hub in `creel.sandbox_hubs`, which would not permit it.
`hubWriteRefusal` now names only one way forward for a `creel` write:
the operator or the hub orch runs it from the prime worktree.
The `internal/sandboxhub/` row of the source tree in `docs/overview.md` now states the `creel` exception.

Which writes are refused does not change, only the refusal text.

## Design decisions

- When the sandbox check itself fails, the refusal of a `creel` write leaves out the cause,
  because resolving it would not permit the write.
  Refusals of other modules' writes still name the cause.
- A run that does own the hub as a sandbox keeps its existing `creel` refusal message.

## To check by hand

- The new test case in `internal/configcli/configcli_test.go` covers a `creel` write from a session without the permit.
  No test there covers a `creel` write whose sandbox check fails.

## Merge danger

**Door:** two-way
**Blast radius:** config
