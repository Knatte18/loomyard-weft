# A shared_build tier runs on the farm, building there first

A tier with `shared_build: true` never went to the farm: `farmBar` kept it local whatever `--host` said.
A .NET hub's tiers all share one build, so none of them could reach the farm.

The farm keeps no build output between runs, since each run checks its tree out fresh in RAM.
So a farm run of such a tier now carries the hub's `gate.build` command as its first command, in the same run as the tier's commands:

- It runs in the build's `dir` under the farm's tree, with the build's `env` rewritten for that tree.
- The build's `gate.build.timeout_min` adds to the tier's timeout, both in the request and in the caller's allowance.
- The farm runs a run's commands in order and stops at the first failure, so a failed build fails that tier run with the build's exit code.
  It writes no separate build record and blocks no other tier.
- The run record's command names the build, then the tier's command.

## Changes

- `farmwire.TierCommand` gains `Env`, entries of that command alone.
  The farm runner applies them over the run's sent entries and beneath the run's own settings, so a build's env cannot undo the farm's HOME, caches or run marker.
  The wire shape changed, so `ProtocolVersion` is 8 and connected farms update.
- `gatecli`: `farmRunRequest` and `runFarmAttempt` take the build step, and `execution.farmBuild` passes the hub's build for a run that opts into it (`buildsFirst`, shared with the local path).
  The budget re-run on the farm builds again too, since it is a fresh run.
- `farmBar` no longer bars `shared_build`.
  It keeps a build-only run local: a run whose scope selected no test class only builds, and on this machine its build record and the blocking of later tiers are the point of that run.
- `rerunAfterFarm` runs the call's build before the local rerun of a shared-build tier, unless the call already ran it.
  Before this, that path never reached the build, which did not matter while no such tier went to the farm.
- The unused `tierSharedBuildLeaf` key name is gone.
- Docs: the `gatecli` and `farmserve` package docs, `docs/dotnet-hub.md`, `docs/overview.md`, and the preamble and index entry of `docs/research/farm-dotnet-live-trial.md`.

## Design decisions

- **Build on the farm, not ship the built output.**
  Sending `bin`/`obj` output would mean a local build before every farm run, plus a large transfer that the tree delta cannot shrink.
  Sending the inputs reuses the tree and NuGet transfer the farm already does.
  The request said to weigh this against the self-building tier once timing figures exist.
  None do: no farm run in the study ran a test, so there is no build time on the farm to compare.
- **A per-command env on the wire, not the build's env in the run's env.**
  Putting the build's variables into the run's shared env would hand them to the tier's commands too, which a local run never does.
  Exporting them inside the shell line would let them override the farm's own settings.
- **A farm build failure fails only its tier run.**
  Each farm run builds its own tree, so one run's failed build says nothing certain about another run's.

## Tests

- `TestFarmRunRequest` gains a build case: the build leads the commands with its dir and rewritten env, and the timeout is the sum.
- `TestFarmBar`: the shared-build row now goes to the farm, and a build-only run stays local.
- `TestFarmListenerLifeCycle` no longer counts a shared-build tier among the runs that never try the farm.
  It now checks that such a tier, with no farm connected, says it stays on this machine and runs the build here before its command.
- `TestDecodePairing` pins the new `env` field name of `farmwire.TierCommand`.
- `TestRunnerMode` checks that a command's own entry replaces the run's entry of the same name, while the run's HOME still wins.

These tests were compiled and vetted but not run before handoff.
No farm run of a .NET tier has run yet, so there is no before/after timing.

## Merge danger

**Door:** two-way
**Blast radius:** farm
