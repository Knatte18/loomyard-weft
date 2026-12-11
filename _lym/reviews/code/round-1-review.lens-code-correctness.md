```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff changes, run concrete inputs through the code step by step.

**Per function or branch: the case run, correct or not**

- `farmDependencies`, the hub language's read fails (unreadable go.sum): returns `nil, nil, cause`. Correct.
- `farmDependencies`, `gate.farm.toolchains` is empty or nil: `toolchains` stays nil and `farmPrograms` counts only the hub language. Correct.
- `farmDependencies`, a toolchain entry equal to the hub language (a typescript hub listing `typescript`): skipped and never added. `farmPrograms` adds the hub language anyway. Correct.
- `farmDependencies`, a Go hub listing `typescript` with no `package-lock.json`: `readLockedTarballs` returns an error (npmlock.go:202-204), so there is a warning and `typescript` is left out of `toolchains`. Correct against the stated contract.
- `farmDependencies`, an extra language whose read succeeds with zero dependencies:
  - python goes through `unversionedToolchain`, so `readLockedPackages` returns `nil, nil` (uvlock.go:194-195).
  - dotnet with no project returns nothing from `worktreePackages`.
  - an npm lock with no packages returns nothing.
  - Each is added to `toolchains`. This matches the summary's design decision.
- `farmDependencies`, a name with no farm language: `hubLanguageOf` errors, so the name is left out. `FarmOf` ignored it before too, so nothing changes. Correct.
- `farmDependencies`, the request is over the frame cap: returns `nil, nil, cause`, and `placeTier` returns a cause placement, so no farm run happens. Correct.
- `placeTier`, the `place` closure: both grant returns, the one from the move's `endWait` and the one from the wait's grant channel, set `toolchains`. A grep shows no other `e.placed(` call in production code. A local grant also gets `toolchains`, which is harmless because only `runFarm` reads it. Correct.
- `placeRun` to `runFarm`: `placed.toolchains` is passed through and used only by `failOnCarriedToolSkips`, which runs once on the first farm result (farmroute.go:411-414). Reruns and moved skips do not judge carried programs again, so they need no toolchains. Correct.
- `farmPrograms`, `toolchains` nil: returns the hub language's programs only. Correct.
- `TestFailOnCarriedToolSkips` setup: on an empty temp root, `go.sum` is absent and returns `nil, nil`. The goSum and nuget kinds never call the toolchain reader, so the nil `e.ctx` is never reached. Correct.

**Findings**

1. MEDIUM, design. `internal/gatecli/farmroute.go:548` (`farmPrograms`), fed from `internal/gatecli/farmchoice.go:270`.
   Summary: whether the request carried a language's dependencies is not what puts that language's programs on the farm run's PATH, so the false failure the Goal reports can still happen.
   - The farm run's PATH gets every toolchain in `RunRequest.ExtraToolchains`.
     The listener sets that list on every run from its own `Provision.Extras`, whatever dependencies the request carries.
     Evidence: `internal/farmlisten/socket.go:243`, `internal/farmserve/runner.go:117-157`.
   - `Provision.Extras` leaves out a language whose toolchain the hub machine cannot read, such as a system node under `/usr`, with only a warning.
     Evidence: `internal/gatecli/farm.go:217-229`, `docs/typescript-hub.md:259-262`.
   - So when a hub has a valid `package-lock.json` but the listener provisioned no node, node is still counted as carried, and a "node is not on PATH" skip still fails a pass that had no failing test.
   - In the reported incident, node's absence cannot have come from the missing lock, because PATH does not depend on dependencies.
     The fix suppresses that failure only because the lock was also missing.
     The commit's `Root-Cause:` trailer names a correlation, not the defect.
   - The Goal's Idea prescribes exactly this signal, so the handler may want to reclass this as `decision`.

2. LOW, design. Same location.
   Summary: the reverse case. When a language's dependency read fails (no or unreadable lock, or a .NET project with no lock or assets file), its programs are no longer counted as carried, even though the listener still puts that toolchain on PATH (`socket.go:243`).
   A farm-side provisioning fault that drops node or dotnet from such a run now goes through as a standing skip instead of failing the pass.
   This weakens the check rather than producing a false failure.

I created no throwaway repositories.

Tool calls:
1. Read `internal/farmlisten/language.go:318-370` and grepped the skip handling in `farmroute.go`. My context lacked the dotnet and go zero-dependency read paths and whether reruns judge carried programs again.
