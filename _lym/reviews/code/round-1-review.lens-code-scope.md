```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the goal points of the decision record. The record is the only answer key and has no `Added after Discussion` entries.

**Decisions (the goal's points under `## Work`)**
- **W1:** move the decisions that `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go` drive through live hubs into I/O-free code. Test them as tier0 rows, and keep a few broad tests over a shared rig for what only a live rig shows.
- **W2:** put back the corrupt-token loop (`"11"` and a 64-character non-hex token) in `TestFarmListenAuthenticatesTheFarm`.
- **W3:** measure the final commit with `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`, two runs per tier, against the base.

**Per change → decision**
- New package `internal/gatecore` (`scope.go`, `guards.go`, `marked.go`, `run.go`, `green.go`, `status.go`, `detach.go`, `detachrun.go`, `doc.go`) and its `*_test.go` tier0 rows → W1.
- The gatecli callers now hand facts to gatecore: `build.go`, `cardverify.go`, `cli.go`, `detachfront.go`, `detachrun.go`, `dotnetscope.go`, `green.go`, `guardscan.go`, `only.go`, `run.go`, `scope.go`, `status.go`, `tierrun.go` → W1.
- Moved helpers and the tests that pinned them are removed: `greenForCall` with `TestGreenForCall`, `callExit` with `TestDetachRun_CallExit`, `markedInTargets` with `TestMarkedTargets`, plus `guardPackages`, `mergeGuards` and `guardsByTier`. `scope_test.go` and `only_test.go` are retyped. All forced by W1.
- New tier0 tests in `detachfront_test.go` and `counters_test.go`, the folded `TestDetachRun_LeaseFile`, and the extended `TestFrontReplay_DeliveredMark` → W1. They take over steps the cut live tests held.
- The three integration files are cut to shared-hub flows; `newDetachRig` gets `step` and its tier0 gets `carry: false` → W1. The `carry: false` change is forced by the shared rig, per commit `1b3b37f79`.
- The `cmd/lym/filelength_test.go` ratchet entry for `tierrun.go` drops from 1089 to 1065 → forced by W1, under PATTERN-file-length.
- `docs/overview.md` and `pattern/PATTERN-leaf-packages.md` list `internal/gatecore` → forced by W1, since a new leaf package needs its import rule recorded.
- The outcome of `docs/research/README.md` and `test-time-remeasure-2026-12-06/report.md` is updated → forced by W1 and W3, under PATTERN-research-preamble.
- Several live checks are dropped with no tier0 row and no kept live step → none (finding 1).

**Per decision → changes**
- **W1:** built by every change above except the dropped live checks.
- **W2:** no change builds it, and none is needed. The base already has the loop: `git show 84d4f84c1:internal/gatecli/farm_integration_linux_test.go` lines 250–254 hold `for _, corrupt := range []string{"11", strings.Repeat("zz", 32)}`, each asserting `"holds no farm token; way forward: remove that file"`. The test is unchanged and still has the loop at `farm_integration_linux_test.go:250`. The change description says the same (`_lym/landing/summary.md`, "What the tests do", last bullet), so this is no finding.
- **W3:** built only in the change description's `## Speed` table (two runs per tier, base and this change, with the stated command). No commit carries figures, and the goal does not ask for them in a commit. Whether those figures are sound belongs to other lenses.

**Findings**

1. **MEDIUM · scope · `internal/gatecli/test_integration_test.go`, `scopes_integration_test.go`, `detachfront_integration_test.go`**
   - **Summary:** the diff drops live-rig checks whose decisions did not move into gatecore and puts no tier0 row in their place. W1 asks to keep broad tests for exactly what only a live rig shows, so it does not license these drops.
   - **What was dropped:**
     - the "plan edited between the front's read and the runner's" step: base `detachfront_integration_test.go:761-774`, in `TestGateTest_DetachedRun_LaunchFailures`, which is gone at head;
     - the prebuilt `lym` store-export steps: base `test_integration_test.go:1458-1520`, in `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild`, where head has no `buildAndExport` or `PrebuiltDir` steps;
     - the hub env module's layering step: base `test_integration_test.go:1444` (the step "inside a hub the env module loads the hub file…"), not found at head;
     - the dotnet inert-only and empty-diff build steps: base `scopes_integration_test.go:607` and `:621`, while head's `TestGateTest_DotnetBuildStep` at `:693` no longer lists them.
   - **The diff's own account:** `_lym/landing/summary.md`, "Design decisions", fourth bullet, says these drops have no tier0 row because "their decisions live outside the moved code". That reason confirms they fall outside W1's move.
   - **Fix:** restore each dropped step as a step of the file's kept shared-rig flow. Where another package's own test already covers the behaviour, name that test instead.

One tool call: `git show` of the three integration files at the base, grepped against head for test functions and the dropped steps. My context held only the diff pieces' file lists for those files, not the base contents. I created no throwaway repository.
