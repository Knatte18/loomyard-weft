# Fail a farm pass on a program skip only when its toolchain was sent

A farm tier run whose tests all passed failed when a test skipped for a program the hub's farm config names as carried.
For a language besides the hub's own, "carried" was read from `gate.farm.toolchains` alone.
When the worktree has no readable dependency file for that language, such as a hub listing `typescript` with no `package-lock.json`,
the farm request leaves its dependencies out with a warning, and the farm run has no `node` on PATH.
The node tests then skipped with "node is not on PATH", and the pass was turned into a failure with no failing test.

## What changes

- `farmDependencies` (`internal/gatecli/farmchoice.go`) now also returns the languages besides the hub's whose dependencies it read.
  A language whose dependencies it left out is not among them.
- The tier run's placement keeps that list, and `runFarm` hands it to `farmPrograms`.
- `farmPrograms` (`internal/gatecli/farmroute.go`) counts the hub language's programs and those of the listed languages only,
  so `failOnCarriedToolSkips` no longer fails a pass on a skip for a program the farm never got.
  A language whose dependencies were sent still fails the pass on such a skip, as before.

## Design decisions

- The carried set is taken from the dependency read the farm request was built from, not read again when the result comes back,
  so the programs judged carried are exactly those of the request that ran.
- A language whose dependency read succeeds with no dependencies still counts as carried:
  an empty dependency list is a read that worked, not a toolchain left out.

## Tests

`TestFailOnCarriedToolSkips` now derives the programs from `farmDependencies` run on a temporary worktree, as the gate does.
Two rows cover a Go hub whose farm config lists `typescript`:
with a `package-lock.json` a node skip fails the pass, and without one it stands.
The second row fails before the fix.
`TestFarmDependencies` takes the new return value.

## Merge danger

**Door:** two-way
**Blast radius:** gate
