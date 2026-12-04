# The farm builds a shared_build hub once per gate call

A `shared_build` tier run sent to the farm ran the hub's `gate.build` command as its first command, in every farm run.
The farm kept no build output between runs, so a gate call that sent two such tiers to the farm built twice there,
and a budget re-run on the farm built once more.
The farm now keeps the tree a passing build left, and the call's later farm runs start from it and skip the build.

## What changes

- **Wire.** `farmwire.RunRequest` gains `BuildKey`, which names the run's build, its first command, by the gate call's id.
  `farmwire.RunResult` gains `BuildReused`.
  Both fields are `omitempty`, and `farmwire.ProtocolVersion` goes from 8 to 9.
- **Keeping a build (`internal/farmserve`).** For a request with a build key, the runner copies the run's tree into the run directory once the first command passed (`keepBuiltTree`).
  The copy is written to `build-incoming` and renamed to `build` once whole.
  When the run ends, the server moves that copy into the hub's build store, `builds/<hub>/<key>` under the RAM root (`buildStore.keep`).
  A key the store already keeps keeps its first build.
- **Reusing a build.** A later request of a kept key gets the kept tree copied into its run's tree in place of the sent one (`buildStore.layOut`).
  The sent tree's data is read and dropped, the build command is left out of what the runner runs, and the result says `BuildReused`.
  A copy that fails empties the tree again, and the run lays out the sent tree and builds as before.
  A key that is no single path name, or a key on a request with no command, is dropped, so that run neither keeps nor reuses a build.
- **Hook in `internal/gaterun`.** `Attempt.FirstPassed` runs once the first command exited 0 with no guard stop and time left, before the next command starts.
  The farm runner uses it to make the copy, and its time counts toward the attempt's timeout.
- **Cache bound.** Each kept build is one cache item (`itemKeptBuild`) under `DefaultCacheBoundMB`, ordered by its directory's modification time, which keeping and laying out set.
  A trim removes it whole.
  A trim runs only while no run holds slots, so it never removes a build a run is copying.
  A server start sweeps kept builds away with the other run files.
- **Caller (`internal/gatecli`).** `farmBuild` returns a `farmBuildStep`: the build step together with the call's `callID` as its key.
  `farmRunRequest` sends the key with the build.
  When the farm reports the reuse, `runFarmAttempt` drops the build from the record's commands and writes `gate test: tierN on the farm reused the build an earlier run of this call left there` to the tier's log.
  Such a run also leaves the base tree out of the held list a budget re-run under the same lease packs against.
  The farm read and dropped that tree, so its tree store took none of the pack's objects.
- **Paths.** `lymdirs.FarmBuildStoreDirName`, `FarmRunBuildName` and `FarmRunBuildIncomingName` name the new directories.
- **Docs.** `internal/gatecli/doc.go`, `internal/farmserve/doc.go`, `internal/farmwire/doc.go`, `internal/gaterun/doc.go`, `docs/dotnet-hub.md`, `docs/overview.md`, the gate template and `pattern/PATTERN-gate-slot.md` now say the farm builds once per call.

## Design decisions

- **The key is the gate call's id.**
  The local build already runs once per call, so the farm matches that scope: the same worktree within one call, and no build carried across calls, whose sources may differ.
  The store is per hub, so one hub's runs never reach another hub's builds.
- **The farm decides the reuse, not the caller.**
  The caller always sends the build command and the tree, and the farm skips both when it keeps the key.
  That needs no lease-level field, and a kept build that a trim dropped costs only a rebuild, never a failed run.
  The cost is sending a tree that is then dropped.
  After the call's first run it is a small delta, since the farm's tree store already holds the commit's objects.
- **The copy is taken right after the build, inside the run.**
  The kept tree has the build's output and nothing the tests wrote.
  The farm's commands run as an unprivileged user inside the run's namespaces, so the runner writes the copy into its own run directory.
  The server, outside the namespaces, moves it into the store by a rename within the RAM root's tmpfs.
- **Kept builds stay until a trim.**
  The farm cannot tell when a gate call ends, so a call's kept build is a cache item like a hub's tree store.
  The cache bound and the least-recently-used trim free it.
- **Copies, not hard links.**
  A test that writes into the build output would otherwise change the kept build under later runs.
  Each directory of a copy gets its owner's write permission, so the copy can be filled and removed.

## Tests

- `TestRunFarmAttempt` in `internal/gatecli` (real listener and farm server) gains a row in which two farm runs of one call share a build.
  The first run builds, and the second passes only from the build's output.
  The second run's log names the reuse and holds no build output, and its record names no build command.
- `TestBuildStoreKeepsALaterRunsTree` and `TestBuildKeyPattern` in `internal/farmserve` cover the copy's modes, modification times and symlinks, a second keep of a key, a missing key, the store's cache items and which keys the farm takes.
- `TestTrimRemovesEveryKindOfItem` now removes a kept build too.
- `TestFarmRunRequest` checks that a request with a build names its key, and that one without names none.
- The JSON field lists in `internal/farmwire` and the protocol number in the `internal/farmlisten` tests follow the wire change.

## To check by hand

- A .NET hub on a real farm, with two `shared_build` tiers in one call: the second tier's log should name the reuse, and its `--no-build` run should find the build's output.
  This holds when the tiers' commands rely on output inside the worktree, as `bin` and `obj` are.
- The size of a kept .NET build against the farm's cache bound.
  A hub whose build output is large fills the bound sooner, and every trim holds new grants until the farm's runs end.
- The farm integration tests under `internal/gatecli` are being reorganised around one shared farm in another change.
  When both land, the new row in `farmattempt_integration_linux_test.go` and its `attemptCase.attempt` helper may need moving onto the shared farm.
  The row's build key must stay unique on a farm that several tests share.

## Merge danger

**Door:** two-way
**Blast radius:** farm
