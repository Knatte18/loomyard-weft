# The farm builds a shared_build hub once per gate call

Every farm run of a `shared_build` tier ran the hub's `gate.build` command as its first command.
The farm kept no build output between runs, so a `lym gate test` call that sent two such tiers to the farm built twice
there, and a budget re-run on the farm built once more.
The farm now keeps the tree a passing build left, and the call's later farm runs start from it and skip the build.

## What changes

- **Wire.** `farmwire.RunRequest` gains `BuildKey`, which names the run's build, its first command, by the call's id.
  `farmwire.RunResult` gains `BuildReused`.
  `farmwire.ProtocolVersion` goes from 8 to 9.
- **Keeping a build (`internal/farmserve`).** For a request with a build key,
  the runner copies the run's tree into the run directory once the build passed.
  When the run ends, the server moves that copy into the hub's build store, `builds/<hub>/<key>` under the RAM root.
  A key the store already holds keeps its first build.
- **Reusing a build.** A later request of a kept key gets the kept tree copied into its run in place of the tree it sends.
  The sent data is read and dropped, the build command is skipped, and the result reports the reuse.
  A kept build that cannot be read or copied makes the run lay out the sent tree and build.
  A run whose tree cannot be emptied after a failed copy ends with no result.
  A key that is no single path name, or one on a request with no command, is dropped.
- **Hook in `internal/gaterun`.** `Attempt.FirstPassed` runs once the first command exited 0 with no guard stop and time
  left, before the next command starts.
  The farm runner makes the copy there, and the copy's time counts toward the attempt's timeout.
- **Cache bound.** Each kept build is one cache item that a trim removes whole, ordered by when it was kept or last
  laid out.
  A trim runs only while no run holds slots, so it never removes a build a run is copying.
  A server start's sweep removes kept builds with the other run leftovers.
- **Caller (`internal/gatecli`).** A run from a kept build leaves the build out of its record's commands,
  and the tier's log says `on the farm reused the build an earlier run of this call left there`.
  Its base tree is not recorded as sent, so a budget re-run under the same lease does not pack against objects the
  farm's tree store never took.
- **Docs.** The package docs, `docs/dotnet-hub.md`, `docs/gate-farm.md`, `docs/overview.md`, the gate config template
  and `pattern/PATTERN-gate-slot.md` say the farm builds once per call.

## Design decisions

- **The key is the gate call's id.**
  The local build already runs once per call, and no build is carried into a later call, whose sources may differ.
  The store is per hub, so one hub's runs never reach another hub's builds.
- **The farm decides the reuse.**
  The caller always sends the build command and the tree, and the farm skips both when it holds the key.
  A kept build that a trim dropped therefore costs a rebuild and no failed run.
  The price is sending a tree that is then dropped.
- **The copy is taken right after the build, inside the run.**
  The kept tree holds the build's output and nothing the later commands wrote.
  The runner writes the copy into its own run directory, and the server moves it into the store by a rename.
  Only a directory is accepted, since the run's user owns the run directory.
- **Copies, not hard links**, so a test that writes into the build output cannot change what later runs start from.
- **Kept builds stay until a trim or a server start**, since the farm is not told when a gate call ends.

## Limits

- Each farm machine keeps its own builds, so a call whose tiers go to two farm machines builds once on each.
- A later run starts from a build made with the tier `env` of the run that built,
  for each variable that env sets and neither the call nor the build's `env` sets.
- That build ran under that run's own directory, so output that records the tree's absolute path names that run's path.
- The farm record of the run that built counts the build in its `wall`, while a later run's does not.

## Tests

- `TestRunFarmAttempt` (real listener and farm server) shows that a failed build keeps nothing,
  and that a second run of a key passes from the first run's build output without building.
- `TestFarmListenerLifeCycle` runs one `lym gate test --host farm` call over two `shared_build` tiers and asserts
  that the build's output appears once and that the second tier's log names the reuse.
- New tests in `internal/farmserve` cover the build store and the accepted keys,
  and the trim test now removes a kept build.
- `TestFarmRunRequest` and the protocol field and version assertions follow the wire change.

## To check by hand

- The demonstration that one call sending two `shared_build` tiers to the farm builds once, keyed by the call's own id:
  check `buildOnceForTwoTiers` in `internal/gatecli/farmrun_integration_linux_test.go`, run from
  `TestFarmListenerLifeCycle`.
- The coverage that a failed first command keeps no build, since a kept failed build would let later runs test stale or
  partial output: check the row `a later run of the call's build starts from the tree the first one kept` in
  `internal/gatecli/farmattempt_integration_linux_test.go`.
- Not run: a .NET hub on a real farm with two `shared_build` tiers in one call.
  The second tier's log should name the reuse, and its `--no-build` command should find the `bin` and `obj` output.
- Not measured: the size of a kept .NET build against the farm's cache bound.
  A large build output fills the bound sooner, and a trim holds new grants until the farm's runs end.

## Merge danger

**Door:** two-way
**Blast radius:** farm
