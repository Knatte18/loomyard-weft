# Judge farm-carried programs from the toolchains the farm run got

A passing farm attempt in which a test skipped for a program the run had on PATH fails, since a pass would leave that test unrun with nothing to end it.
Until now the gate call decided which programs the run had from the dependencies it could read:
a language `gate.farm.toolchains` names counted once the worktree's lock files for it could be read.
The run's PATH comes from the toolchains the farm listener provisioned instead, so the two could disagree:

- a hub with a readable `package-lock.json` whose listener could not read a local node failed its pass on a node skip, though the run never had node;
- a hub with no lock for a configured language passed a run whose provisioned toolchain had gone missing on the farm.

The farm's run result now names the extra toolchains the run had on PATH, and the gate call judges carried programs from those alone, beside the hub language's own.

## Changes

- `farmwire.RunResult` gains `ExtraToolchains` (`extra_toolchains`, omitted when empty), and `ProtocolVersion` moves from 12 to 13 for the new field.
- The farm runner (`internal/farmserve/runner.go`) copies the run request's extra toolchains into the result.
  A run whose extra toolchain the farm lacks is refused before it starts, so the request's list is the run's PATH.
- `internal/gatecli`: `runFarmAttempt` keeps the result's list in `tierResult.farmExtraToolchains`,
  and `farmPrograms` takes those toolchains instead of the languages whose dependencies the request carried.
  `farmDependencies` no longer returns that language list, and `placement` drops its `toolchains` field.
- The failing line now says the run had the program on PATH, and its way forward points at an incomplete toolchain distribution on the farm instead of a toolchain the listener could not read.
- `TestFailOnCarriedToolSkips` drives the list from the attempt's result instead of a `package-lock.json` in the worktree, with rows for a configured toolchain the run got and one it did not get.
- `docs/gate-farm.md`, `internal/gatecli/farmdoc.go` and `internal/farmwire/doc.go` describe the new rule.

## Design decisions

- The farm runner, not the listener, fills the field, so it reports what the run's PATH held rather than what the listener asked for.
- The protocol version moves because a gate call of this build relies on the field: a listener or farm of the older build, which never fills it, is refused rather than read as having given the run no extra toolchain.
- No figure is claimed: the change is a correctness fix of which skips fail a pass, covered by the table test of `failOnCarriedToolSkips`.

## Merge danger

**Door:** two-way
**Blast radius:** farm

The protocol bump makes the farm update to the hub's build and the listener restart on the replaced binary, as on any protocol change.
A revert moves the version back and the same update brings the farm along again.
