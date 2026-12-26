```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points and the one added decision (lens code-scope).

**Per change**

| # | Change | Traces to |
| --- | --- | --- |
| 1 | `UnrestoredError` in `worktreePackages`; `RestoreProjects` (`nugetrestore.go`); `farmDependencies` and `restoreProjects` restore before the placement | Fault 2, restore first |
| 2 | `placeTier` refuses a pinned call when the restore fails, and runs any other call here | Fault 2, a pinned call refuses |
| 3 | `hasCurrentRestore` rejects an assets file that records an error; `os.Chtimes` after a restore | Forced by 1: a failed restore also writes the assets file, and one that changes nothing leaves it old |
| 4 | `farmDependencies` returns an error instead of a string, with its test caller | Forced by 1 and 2 |
| 5 | `dotnetSwitches` and `withDotnetSwitches` in `gateenv.go`; `gateSetEnvNames`; the `TestGateEnv` rows and its rename | Fault 3. The `gateSetEnvNames` edit is forced, since that list names every variable the gate sets |
| 6 | `errorLines` and `addErrorLine` in `tierFailedRun` and `vstestCounter`; the counter and report test rows | Fault 5. The counter edit is needed because a `vstest` farm run's lines come from it |
| 7 | `NuGetAudit=false` in `languages.yaml` | Fault 4 |
| 8 | The same entry in `netkit/languages.go` and `farmserve/language_test.go` | Forced by 7: a contract test holds the module's set to the table |
| 9 | `farmdotnet_integration_linux_test.go` changes | Forced by 1 and 2: the test covers the refusal and the restore |
| 10 | `docs/dotnet-hub.md`, `docs/gate-farm.md`, and the `gatecli`, `farmdoc.go` and `farmcaller` package docs | Forced by 1, 2, 5, 6 and 7 |
| 11 | The study's preamble and its README entry | Forced by `PATTERN-research-preamble` |

No change traces to nothing.

**Per decision**

| Decision | Built by |
| --- | --- |
| Fault 2: restore before the placement, which also fetches a package this machine lacks | 1, 3, 4, 9 |
| Fault 2: a pinned call refuses when the restore fails | 2, 9 |
| Fault 3: the workload switch for every .NET build and tier on the hub's machine | 5. All three build and tier paths take it from `gateEnv`: the call's own environment (`run.go:265`), and the red-first checkout build (`redfirstcheckout.go:285`) and `BuildWorktree` (`worktreebuild.go:134`) through `worktreebuild.go:78` |
| Fault 5: the distinct error lines up to a cap | 6 |
| Fault 4: `NuGetAudit=false` in the farm's settings | 7, 8 |
| Fault 4: measure one restore before and after | None; the added decision waives it |
| Added decision: no restore measurement in this run | No code needed. `_lym/landing/summary.md` names the study for the before figure and says the effect is not measured, and the study's preamble says the same |

**Checked, no finding**

- `dotnet format style` in `internal/unusedimports/remover.go:48` still gets only the two build-server switches. It is a loom format step (`internal/loomcli/formatstep.go:42`), not a build or tier a gate runs, so fault 3 does not ask for it.
- A project with a lock file is not restored first, so a package it names that this machine lacks still refuses the call. The goal asks for a restore only where a project has no current restore result, and it describes that refusal as existing behaviour.

**Findings:** none.

**Tool calls**

1. A grep for `worktreeBuild`, `hubEnv`, `os.Environ()` and `BuildWorktree` callers, plus `internal/unusedimports/remover.go:35-75` and its callers. My context lacked the red-first build's environment path and whether the import remover runs inside a gate.

I created no throwaway repository.
