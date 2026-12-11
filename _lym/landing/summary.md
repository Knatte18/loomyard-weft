# Count a farm toolchain as carried only when its dependencies were read

A farm run whose tests all passed failed anyway when three node tests skipped with "node is not on PATH",
the first being `internal/farmlisten` `TestNPMLockContract`.
The hub's `gate.farm.toolchains` listed `typescript`, but the repository has no `package-lock.json`.
`farmDependencies` then read no typescript dependency and only warned,
while `farmPrograms` still counted node as a program the farm run carries,
so `failOnCarriedToolSkips` turned the node skips into a failure.

Now `farmPrograms` counts a configured language's programs only when `farmDependencies` read that language's dependencies.
A skip for a program of a language whose dependencies were left out stands, as for any program the farm lacks.

## Changes

- `internal/gatecli/farmchoice.go`: `farmDependencies` also returns the languages besides the hub's whose dependencies it read.
  `placeTier` stores them on the `placement` through a `place` helper that both grant returns go through.
- `internal/gatecli/farmroute.go`: `runFarm` takes those languages and passes them to `farmPrograms`,
  which uses them instead of `cfg.Farm.Toolchains`.
  The hub's own language always counts.
- `internal/gatecli/farmroute_test.go`: `TestFailOnCarriedToolSkips` now derives the carried languages by calling `farmDependencies` on a temporary worktree.
  Two new cases cover a Go hub listing `typescript`:
  with a `package-lock.json` a node skip fails the pass, and without one it stands.
- `docs/gate-farm.md` and the `internal/gatecli/farmdoc.go` package doc say a configured language counts only when its dependencies could be read.

## Design decisions

- The signal is the dependency read, not the toolchains the listener provisions.
  A language counts once its dependencies were read, even if they are later dropped because they could not be sent.
- The signal is a proxy.
  The farm run's PATH comes from the listener's provisioned extra toolchains (`internal/farmlisten/socket.go`, from `Provision.Extras`),
  whatever dependencies the request carries.
  Two cases stay wrong:
  a hub with a readable `package-lock.json` whose listener provisioned no node still fails on a node skip,
  and a hub with no lock no longer catches a provisioned node gone missing on the farm.
  Judging carried programs from the provisioned toolchains is left as follow-up work.

## To check by hand

- `internal/gatecli/farmroute.go` `farmPrograms`: the dependency read decides whether a language's programs count, while the PATH on the farm comes from the provisioned toolchains.
  Confirm the two wrong cases under Design decisions are acceptable until the follow-up lands.
- `internal/gatecli/farmdoc.go` and `docs/gate-farm.md`: the failure rule for upkeep calls used to count every language `gate.farm.toolchains` names.
  Confirm both now state the read condition clearly.
- The comments on `placement.toolchains` (`internal/gatecli/farmchoice.go`) and on `farmPrograms` say the farm request carries or carried these languages' dependencies.
  They are the languages whose dependencies were read; `internal/gatecli/farmattempt.go` can still drop them unsent.
  The comments are inexact, and this change leaves them as they are.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
