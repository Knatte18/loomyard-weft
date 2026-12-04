```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the goal points of the board entry under `## Goal` and to the record's `Added after Discussion` entries.

**Decisions** (the board entry under `## Goal`, plus the record's added entries)
- G1: share one started listener and farm server across the tests that only need a live farm.
- G2: start a fresh listener and farm only for the tests that judge a farm's start or its loss.
- G3: run the farm's dependency fetch once per package.
- G4: keep every assertion.
- G5: measure the package before and after on the same machine, and put both numbers in the change description.
- A1 (Added after Discussion, Measurement calls): at most three whole tier2 calls of `./internal/gatecli` with `--host local`, run one at a time.

**Per change**
- C1: `TestFarmFlowsOnOneLiveFarm`, plus the split of `startFarm` into `pair` and `connect` (`farmrun_integration_linux_test.go:232-245`, `:611-640`). Traces to G1.
- C2: `TestRunFarmAttempt` becomes `runAttemptRows(t, rig)` (`farmattempt_integration_linux_test.go:176-330`). Traces to G1.
- C3: the fallback table becomes `fallbackCase`, `fallbackCases()` and `farmRig.runFallbackCase` (`farmroute_integration_linux_test.go:84-330`). Traces to G1. The no-farm rows now run before `connect`, which the sharing forces.
- C4: `TestFarmRunMatchesLocalAndSeesTheWorktree` becomes `matchLocalAndSeeTheWorktree`. The tier4–7 declarations move up front, and the local half gets `--host local` (`farmrun_integration_linux_test.go:615-618`, `:683-691`). This is forced by C1: the farm is now live during the local half, and a listener re-read of a half-written config can drain it.
- C5: `TestFarmRunGetsTheModulesItLacks` becomes `getTheModulesItLacks` (`farmmodules_integration_linux_test.go:99-192`). Traces to G1. Running it last is forced by C1.
- C6: the file-header and doc-comment rewrites in the four files. Forced by C1–C5, since they make the old comments stale.
- Nothing in the diff lacks a decision, so there is no unrequested scope.

**Per decision**
- G1: built by C1, C2, C3 and C5, with C4 forced.
- G2: built by leaving four tests on their own `newFarmRig` and `startFarm`: the life cycle (`:391-407`), the stalled client (`:897-900`), the farm status (`:1028-1029`) and the authentication test. The .NET tests keep a farm of their own; they need a .NET hub, and the umask and root-mode variants judge a farm's start.
- G3: only partly built (finding F1).
- G4: built. No assertion is removed. C4 adds a `--host local` argument and leaves every assertion as it was.
- G5: carried by the change description, not by the diff. That is the handler's to check.
- A1: the change description says each figure comes from one whole tier2 `--host local` run; the diff cannot confirm it.

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `internal/gatecli/farmrun_integration_linux_test.go:391-400`, `:897-900`, `:1028-1029`
- summary: The diff does not run the farm's dependency fetch once per package (G3). Only the flows merged into `TestFarmFlowsOnOneLiveFarm` share one provisioning. Every test that keeps its own farm still builds a fresh `newFarmRig` and `startFarm`, and pays the listener's toolchain send and the farm's cold build again: the life cycle, authentication, stalled-client and farm-status tests, plus the .NET tests through `newDotnetFarmRig`. Nothing shares a toolchain or dependency store across the package's farm servers.
- evidence: `farmrun_integration_linux_test.go:394` and `:900` call `newFarmRig(t)`, and `:1029` calls `rig.startFarm(t)`. The change description says so itself under "The toolchain is sent once": "Tests with a farm of their own still pay this setup each." It names no parent correction for this.
- fix: Give the farm servers of the package's tests one toolchain and dependency store between them, so the fetch runs once per package; or defer to the parent if the narrower reading is meant.

Tool calls:
1. `git log` grep for the fabricengine test-cost commits, plus `internal/gatecli/farmattempt.go:55-100`. I needed what "the farm's dependency fetch" refers to in code: the `farmTree.Dependencies` and `Toolchain` seams.
2. A grep of the .NET farm test files and `farmrun_integration_linux_test.go:1025-1035`. I needed to know which tests still start their own farm, and whether they judge a farm's start or its loss.

I created no throwaway repositories.
