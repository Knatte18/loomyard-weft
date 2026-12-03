# Research: a .NET hub's fast tier on the farm against a local run

Adds `docs/research/farm-dotnet-live-trial.md` and an entry for it in `docs/research/README.md`.
No code changes.

The `lym-csharp` hub, a .NET 10 solution with 138 fast NUnit tests, sent a gate tier to Septim's farm for the first time.
The same tier ran locally on Neve for comparison.
The report gives each run's host, transfer time, packages sent, build and test times, tier wall time, exit code and result.

## What the report finds

No farm run ran a test, so the farm's results cannot be compared with the local ones.
Two faults stand in the way:

- A tier with `shared_build: true` never reaches the farm.
  `farmRoute` in `internal/gatecli/farmroute.go` refuses the farm to such a tier whatever `--host` says, and prints no notice.
  Both of the hub's own tiers use the shared build, so a call with `--host farm` ran on Neve.
- On the farm, `dotnet` does not start.
  A self-building copy of the tier ended at once with exit 127 and `sh: 1: dotnet: Permission denied`, cold and warm alike.
  The tree and the NuGet packages arrived; the failure is in starting the .NET host.

The second warm run sent no packages and almost no tree, so the farm kept both between runs.
The report does not decide whether `farm-dotnet-warm-tree` is built:
both faults come first, since no .NET tier can run on the farm, warm tree or not.
It lists the two follow-ups: make `dotnet` start on Septim, and let a `shared_build` tier build on the farm or print a line when it stays local.

## Design decisions

- The shared-build tiers could not give farm figures, so the runs used a manual tier2,
  added to the `lym-csharp` hub outside this repository:
  tier0's filter with `shared_build: false` and a command that restores and builds itself.
  The hub's own tiers are unchanged.
- The report keeps the `--host farm` call that ran locally as a finding, not as a farm run.
- Local figures come from three runs: tier0 cold, tier0 warm, and tier2, so the farm's tier2 runs have a like-for-like local run.
- The run's figures were taken from the hub's gate run records, one call at a time in the foreground.

## To check by hand

- The report's account of why `dotnet` is denied on the farm, in the "Result" section of `docs/research/farm-dotnet-live-trial.md`,
  mentions the tar stream's file modes and the farm's umask only as unchecked context:
  it says the cause was not traced and that whether the sent host arrived executable was not read.
  Check that the wording claims no cause.
- The report says what else Neve ran during the tier0 farm-asked run was not recorded,
  so that run's slower times against the second local run are unexplained.

Closes nothing: the entry is research, and both faults it names remain open.

## Merge danger

**Door:** two-way
**Blast radius:** docs
