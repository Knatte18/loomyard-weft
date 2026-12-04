---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: decision
    location: internal/gatecli/farmroute.go#farmBuild
    summary: The board entry asks to build once on the farm host, but each shared_build farm run, and each budget re-run on the farm, runs the whole build again, so a call that sends two such tiers builds twice there; the record holds no added entry that rules on this.
    fix: "Two choices for the run's parent: accept a build per farm run, as internal/gatecli/doc.go, docs/dotnet-hub.md, docs/gate-farm.md, internal/gateslot/template.yaml and the change description now state (no code change); or build what is missing, a build kept on the farm across the runs of one call, so the build runs once there. Unverified: whether the farm can keep any output between runs, since farmserve checks each run's tree out fresh in RAM."
prior:
  - id: F1
    status: resolved
    answer: TestRunFarmFallsBackAndRerunsLocally gains two shared_build rows. With the build call in rerunAfterFarm removed, the first row writes two records instead of three and no build-marker in the prime, and the second row writes two records with none blocked, so both rows fail.
  - id: F2
    status: resolved
  - id: F3
    status: open
    answer: Held by the parent, and the decision record lists no added entry that settles it, so it is carried as F1.
  - id: F4
    status: resolved
    answer: The fixer's order is right. A local build gets the call env and then its own env, so the build's env wins. The farm build now sends the call's values of the tier's env names and of GOFLAGS, then the build's env. The farm runner then unsets the session-bus names for every command. The farmRunRequest comment and doc.go state the bound for a name the call env lacks.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [MEDIUM] A farm build runs once per farm run, not once on the farm host

**Location:** `internal/gatecli/farmroute.go#farmBuild`

**Issue:** `farmBuild` hands `e.cfg.Build` to every farm attempt of a run for which `buildsFirst` holds.
That covers `runFarm`'s attempt and `rerunOnFarm`'s budget re-run, so each farm run of a `shared_build` tier rebuilds the whole build.
The board entry's idea reads "build once on the farm host".
The docs now state the per-run build consistently.
The parent still has to rule on this choice, and no added entry records a ruling, so the finding carries over unchanged.

## Focus verdicts

- **`rerunAfterFarm`'s build call.**
  If that call is removed, the two new rows of `TestRunFarmFallsBackAndRerunsLocally` fail.
  Each row has a farm attempt that crashes with `exit 134`, which makes the gate rerun the tier on this machine.
  The first row's build touches `build-marker` only when it runs in the prime.
  Its assertions want three records, with record 1 a local build record (`Build`, no `Host`) and the marker present.
  The second row's build fails only in the prime.
  It wants three failed records, with record 2 blocked by `exe.buildFailure`.
  When the build fails, `runBuild` writes the build record, appends the build to `e.failed` and sets `buildFailure`/`buildExit`, so later opted-in tiers of the call are blocked.
  `rerunAfterFarm` prints "the local rerun of tierN did not run, since the build failed; see <log>".
  `report` then calls `reportBlocked`, which prints "tierN did not run, since the build failed" and writes a blocked record without `Rerun`.
  The first line covers the farm attempt that already ran, as F11 asked.
  The second line follows from the existing local path, which the fix chose to leave as it is.
  Not a defect.
- **Farm build env against local build env.**
  A local build runs with `lease.InheritEnv(e.env)` followed by `renderBuildEnv(step)`, and it never sees the tier's env or the GOFLAGS that `tierCommandEnv` rewrites.
  A farm build starts from the run's sent env, which carries the tier's env and test-cache GOFLAGS.
  Its own `TierCommand.Env` then carries the call env's value of each tier env name that is not in `farmDroppedEnv`, and of GOFLAGS, and then the build's env.
  `farmserve` applies the sent env first, then the command's own entries, then the final settings.
  `FinalEnv.Unset` removes `sessionBusEnv` from every command, so no command gets a session-bus variable, even when `gate.build.env` sets one.
  If the call env lacks a name, the build keeps the tier's value.
  The `farmRunRequest` doc comment and `internal/gatecli/doc.go` both state that gap.
  `TestFarmRunRequest` checks the build's entries, `SHADOW=b` (the call's value, which the tier's `SHADOW=a` overrides in the run env) and the rewritten `OUT`, with the dropped names in the call env and absent from the build's entries.
  Code, test and comments agree.
- **Farm build timeout or crash.**
  `finishTierRun` prints `TierTimeoutLine` with the summed bound from `farmTimeout`.
  `farmRerunCause` reads a build killed by a crash signal, with no failing test, as "crashed its test runner on the farm", and the local rerun then runs the build first.
  `internal/gatecli/doc.go` states both cases, and `docs/dotnet-hub.md` says "a build's timeout or crash reads as the tier's".
  Not a defect.
- **How often the build runs, across docs.**
  `doc.go`, `docs/dotnet-hub.md`, `docs/overview.md`, `docs/gate-farm.md` and the template's two lines each say the build runs once per call on this machine and again as the first command of each farm run.
  `pattern/PATTERN-gate-slot.md` says the same.
  F3 above still holds the question of whether the board entry accepts that.
- **History and placement.**
  `newRunHistory` skips build records, and a local tier record's wall starts after `runBuild` returns.
  A farm record's wall starts at the lease grant, so it holds the build.
  `doc.go`'s Bound line says this.
  It also names both runs of a `shared_build` tier that stay on this machine: a build-only run (`farmBar`'s `run.buildOnly` case) and the local rerun after a farm attempt.
  Correct.
- **Merge danger.**
  `Door: one-way` matches the diff, which changes `farmwire.TierCommand` and raises `ProtocolVersion` to 8, a wire format the separate `lymfarm` binary reads.
  `Blast radius: farm` covers what a wrong change breaks: farm runs, which every farm caller must update for, and the routing of `shared_build` tiers to the farm.

## Rejected

- `_lym/landing/summary.md` lags behind the fixes.
  Its first bullet gives the farm build only "the build's `env` rewritten for that tree", without the call's values of the tier's env names and of GOFLAGS.
  Its Docs bullet leaves out `docs/gate-farm.md`, `internal/gateslot/template.yaml` and `pattern/PATTERN-gate-slot.md`.
  Its Tests section leaves out the two new rows of `TestRunFarmFallsBackAndRerunsLocally`.
  These are not BLOCKING, and this incremental round raises new findings only at BLOCKING, so none is raised.
- `pattern/PATTERN-gate-slot.md`'s new line, "A tier run sent to the farm runs the build again as its first command there", leaves out "that opts into it" and says "again" even when no local build ran first.
  The bullet before it supplies the context, so this falls below BLOCKING.
- The two new `TestRunFarmFallsBackAndRerunsLocally` rows each start a real farm.
  They are the coverage F1 asked for, so they are no test-economy finding.
