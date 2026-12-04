# A shared_build tier runs on the farm

A tier with `shared_build: true` used to stay on the hub's machine, so a .NET hub, whose tiers all share one build, sent nothing to the farm.
Such a tier's run now goes to the farm and runs the hub's `gate.build` command there, as the first command of that run.

## What changes

- `farmBar` in `internal/gatecli/farmroute.go` no longer keeps a `shared_build` tier local.
  Among the runs of a `shared_build` tier, the shared build now bars only the build-only one, whose scope selected no test class (`run.buildOnly`).
  The other bars, such as a set `memory_mb`, a TRX results file or an `-overlay` flag, stay.
- `farmRunRequest` puts the build first among the run's commands, in the build's `dir` in the farm's tree.
  The build's `gate.build.timeout_min` adds to the tier's bound, through `farmTimeout`.
- The build's environment is the run's environment with two layers laid over it:
  the call's own value of each variable the tier's `env` sets and of `GOFLAGS`, then the build's own `env`.
  It therefore builds as a local build does, which sees neither the tier's `env` nor its test cache flag, with one exception:
  a variable the call lacks keeps the tier's value, since a sent entry cannot unset one.
- A build that fails on the farm fails that tier run with the build's exit code.
  It writes no build record and blocks no other tier.
- A `shared_build` tier rerun on this machine after its farm attempt runs the call's build first, unless the call already ran it (`rerunAfterFarm`).
- `buildsFirst` in `internal/gatecli/build.go` names the one condition, "opts into the build and is no guard or vet step", for the local and the farm path alike.
- The docs (`docs/dotnet-hub.md`, `docs/gate-farm.md`, `docs/overview.md`), the gate template and `pattern/PATTERN-gate-slot.md` say the build runs again per farm run.
  The research notes record the open item as settled.

## Design decisions

- **The build runs again in each farm run.**
  The farm keeps no build output between runs, so each run builds its own, rather than the hub sending built output or the farm building once per call.
- **A per-command `Env` on `farmwire.TierCommand`.**
  The build needs an environment other than the tier's, so a command's own entries replace the run's entries of the same names on the farm (`internal/farmserve/runner.go`).
  The field is `omitempty`, and `farmwire.ProtocolVersion` goes from 7 to 8.
  Stored pairings stay decodable across the bump, but a farm that speaks another protocol takes no run until it runs this build's `lymfarm`.
- **Timing.**
  A `shared_build` tier's farm records count the build in `wall`, while its local records do not, so the machine choice weighs a farm run with its build against a local run without it.
  The farm's result names no command that ended the run, so a build's timeout reads as the tier outliving its summed bound, and a build killed by a crash signal with no failing test reads as a crash of the tier's test runner.

## To check by hand

- A tier run with `shared_build: true` on a real farm host, which the integration tests under `internal/gatecli` and `internal/farmserve` do not replace.
  The weighing of this against a self-building tier needs the timed farm runs, which are still open.
- The build runs in every farm run of a tier rather than once per call (`internal/gatecli/farmattempt.go`, `farmBuild` in `internal/gatecli/farmroute.go`).
  A hub with many `shared_build` tiers pays the build once per farm run, and a tier run again on the farm builds again,
  so check the cost against a local call, which builds once.
- The farm's result gives no signal for which command ended the run, so a build's timeout and crash read as the tier's (`internal/gatecli/doc.go`, Build step).
  Check that the message a reader gets for these two cases is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** farm
