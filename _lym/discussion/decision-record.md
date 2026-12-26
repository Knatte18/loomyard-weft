## Goal

```markdown
Four faults in how `lym gate test` runs a .NET hub, from the C# farm trial (`docs/research/csharp-farm-trial.md`).

## A gate pinned to the farm runs locally when a .NET project is not restored (fault 2)

A direct call with `--host farm` and the first gate of two of four runs under `beam.gate_host: farm` ran on Neve.
Each had a project with no lock file and no restore result as new as its project file.
A fresh worktree is always so, and so is one whose writer built only some projects.
The gate prints the reason and exits 0, while a package missing from this machine's folder refuses the call.

- `worktreePackages` returns the error (`lymnet/farmcaller/dependencies.go`).
- `placeTier` turns it into a local placement without asking whether the call is pinned to the farm
  (`internal/gatecli/farmchoice.go`).

Idea: run `dotnet restore` in the worktree before the placement when a project lacks a current restore result.
That also fetches a package this machine lacks.
If the restore fails, a pinned call refuses instead of running here.

## Local .NET gates leave on the workload check tied to the CLR crash (fault 3)

`dotnet test --no-build` in a gate on Neve ended with `Internal CLR error. (0x80131506)`, exit 134.
The gate's one rerun passed.
`docs/research/dotnet-clr-crash-cause.md` names the SDK's background workload update check as the likely cause.

- The farm's .NET row sets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true` (`internal/langtable/languages.yaml`).
- A gate on the hub's machine gets only the switches of `BuildServerOffEnv` (`internal/proc/buildserver.go`).

That the check caused this crash is not shown: a gate on Neve writes no crash report.

Idea: set the same switch for every .NET build and tier a gate runs on the hub's machine.

## A failed build on the farm reports only its last error (fault 5)

A landing gate failed on three `NU1008` errors, one per project.
The failure report named one for tier0 and another for tier1; the third stood only in the log.

- `tierFailedRun` keeps `lastErrorLine` alone for a farm run that read no test (`internal/gatecli/failurereport.go`).
- On the hub's machine the shared build is a step of its own, whose report keeps its last lines.

The task `dotnet-gate-several-projects` changes the same function,
so that a tier that fails before any test shows its error line on every machine.

Idea: list the distinct error lines of such a run up to a cap, not the last one.

## Each NuGet restore on the farm spends about 6 s on an audit it cannot make (fault 4)

Every restore on Septim took 5.7 to 6.9 s for a project with packages, against 0.2 to 0.4 s on Neve, and gave two `NU1900` warnings per such project.
The audit is the likely cause; no run was made with it off.
A solution that treats warnings as errors would probably fail on the farm for this alone.

- The farm's .NET settings do not turn it off (`run_settings` of the dotnet row in `internal/langtable/languages.yaml`).

Idea: set `NuGetAudit=false` among those settings, since MSBuild reads an environment variable as a property.
A project that sets the property itself still wins.
Measure one restore before and after.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-26): No restore measurement in this run

Decision: This run measures no restore. The after figure for NuGetAudit=false is taken once the change is landed and deployed to the farm, outside this run; the change description names docs/research/csharp-farm-trial.md for the before figure and says the after figure is not measured.

Rationale: The farm server runs the installed lym, whose .NET row lacks the setting until this lands and is deployed, so the after figure cannot be taken here.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - assets-outside-obj-refuses-for-good (class design, severity MEDIUM, open in rounds 1)
  - kept-off-runs-local-after-failed-restore (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
