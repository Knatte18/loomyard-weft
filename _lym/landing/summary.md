# Judge farm-carried programs from the toolchains the run got

A passing farm run whose test skipped for a missing program fails when the run had that program on PATH.
Until now `farmPrograms` in `internal/gatecli/farmroute.go` counted a configured language's programs as carried when `farmDependencies` could read that language's dependencies.
The farm run's PATH comes from `RunRequest.ExtraToolchains` instead, which the listener sets from its provisioned extras.
That left two wrong cases:

- a hub with a readable `package-lock.json` whose listener provisioned no node still failed a pass on a node skip;
- a hub with no lock no longer caught a provisioned toolchain that went missing on the farm.

The farm now names the extra toolchains the run had, and the caller judges carried programs from that list.

## What changes

- `farmwire.RunResult` gains `ExtraToolchains` (`extra_toolchains,omitempty`), and `ProtocolVersion` goes from 12 to 13.
- `runRequest` in `internal/farmserve/runner.go` fills it from the request's `ExtraToolchains`.
  The listener relays the result as the same type.
- `runFarmAttempt` copies it into the new `tierResult.farmExtraToolchains`, and `runFarm` passes that to `farmPrograms`.
- `farmPrograms` takes `[]farmwire.Toolchain` in place of language names.
  It counts the hub language's programs and those of each extra toolchain the result names.
  A language `gate.farm.toolchains` names counts only when the listener gave the run its toolchain, whatever lock the worktree holds.
- `farmDependencies` no longer returns the languages whose dependencies it read, and `placement.toolchains` is gone.
- The failing line now says the run "had" the program on PATH,
  and its way forward names an incomplete toolchain distribution on the farm in place of a toolchain the listener could not read.
  A provisioned toolchain whose binary is gone is refused by `findToolchain` before any test runs,
  so this path is reached when the binary is present but another program of the language's farm block, such as `npm` beside `node`, is not.
- `docs/gate-farm.md` and `internal/gatecli/farmdoc.go` describe the new rule.

## Design decisions

- The list travels back on the run result rather than the lease grant: it states what the run had on PATH, which is what the skip check judges.
- `ProtocolVersion` changes, but `HandshakeVersion` stays at 1, so a farm and a listener of different protocol versions still complete the handshake.
  The listener then sends that farm no Provision and refuses each run on it (`internal/farmlisten/relay.go`),
  until `lym gate farm pair` run from the prime hands the farm this build's `lymfarm`.
  The listener also refuses a gate call of another protocol version at its lease request (`internal/farmlisten/socket.go`).

## To check by hand

- No test runs the runner's fill of `RunResult.ExtraToolchains` at `internal/farmserve/runner.go:232`, nor the listener's relay of it.
  A new row in `TestRunFarmAttemptJudgesOnTheCallersSide` pins the copy in `runFarmAttempt`, and `TestFailOnCarriedToolSkips` sets `farmExtraToolchains` by hand.
  A runner test would need a second language's toolchain on the test host, which no runner integration test assumes today.
  Check on a farm with an extra toolchain provisioned that a run's result names it,
  for example by a tier whose test skips for `npm` failing the pass.

## Merge danger

**Door:** two-way
**Blast radius:** farm
