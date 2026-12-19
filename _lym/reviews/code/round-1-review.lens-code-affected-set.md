```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for everything outside the touched lines that calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the set I found and whether it is covered**

1. **`TestName_SweepsHubs` now builds one fixture and runs its three steps in order, without `t.Parallel` on the steps.**
   - `newSweepFixture` / `sweepFixture`: only called from this test (`internal/machinecli/sweep_integration_test.go:69,115`). Its doc comment now says it builds "the sweep flow". Covered.
   - Subtest names: no doc, stencil, fixture or gate config names them. Covered.
   - `docs/research/speed/*/report.md` (lines 299 and 203) and `docs/research/speed/fabric-test-speed-survey-2026-11-03.md:316` name the test or `sweepFixture`. All are dated measurement reports, so they are not expected to follow the code. Covered.
   - PATTERN-test-speed "Tests run in parallel" (`pattern/PATTERN-test-speed.md:290`) allows leaving out `t.Parallel` for a shared fixture. The test's doc says the steps depend on each other. Covered.
   - The top-level test count stays at 15, so the test-count ratchet is unaffected. Covered.
   - The cost baseline only goes down (`pattern/PATTERN-test-speed.md:378-380`), so no `lym gate baseline raise` is needed. Covered.
   - `_lym/landing/summary.md`'s account of this flow is **not covered**; see the finding.
2. **The collision step's machine-file check changes from `Errorf` to `Fatalf`.** This is stricter, not looser, so no `Loosened-Check:` trailer is needed. Covered.
3. **The forget step no longer runs and checks its own rename.** The rename step's `code != 0` → `Fatalf` (line 134) still holds that check, no looser, in the same test, so the rubric does not count it as removed. Covered.
4. **`TestStart_HandsEachPlacedWindowToThePlacementChild` now shares one hub across its rows, runs the failed hand-off first, and stops at the first failed row.**
   - The test name and row names are named nowhere outside the file. Covered.
   - The doc comment's claim matches the code. In the failed row `lymPath` does not exist, so `kwinplace.Arm` and `Spawn` start nothing in the hub (`internal/kwinplace/child.go:67,107`), and the row asserts the places file is empty (line 185). Covered.
   - The summary's account of this test matches the code. Covered.
5. **Commit message (627d5fc0):** no trailers and none needed. It describes both folds correctly. Covered.
6. **Declared PATTERN changes:** the directive declares none. No stencil or rule document describes these tests. Nothing to check.

**Findings**

- **MEDIUM · consistency · `_lym/landing/summary.md`:** the summary says "The refusal writes nothing, so the rename starts from the same state it started from before". That is false: the refused collision changes hub a's board before the rename runs.
  - Evidence: `checkHub` calls `d.pull(boardDir)` before it can refuse (`internal/machinecli/set.go:177`). In production that is `pullBoard`, which runs `fabricengine.NewBolt(boardDir).Pull` (`internal/machinecli/cli.go:122,203-207`). So hub a's board pulls `o-old` and `o-neve` from origin during the refusal (`sweep_integration_test.go:88-89,117-118`).
  - Effect: the rename step's `o-old: osl46` assertion (`sweep_integration_test.go:144`) now runs with `o-old` already on hub a's local board. In the base version it was held only by origin (base `sweep_integration_test.go`, `RenameSweepsEveryHub`, fresh fixture per subtest).
  - Fix: correct the claim. Or restore the precondition, for example by having the second clone push a new beam under osl-1046 to origin only, in the rename step after the refusal, and asserting the rename sweeps it to osl46.

**Tool calls**
- A grep across the repo's `.go`, `.md` and `.yaml` files for the changed test symbols, plus the ranking doc's machinecli row: to find callers and docs outside the manifest.
- `pattern/PATTERN-test-speed.md` (cost baseline, test count and parallel rules) and the header of `docs/benchmarks/test-package-cost-ranking.md`: the manifest read only the first 60 lines of the pattern file.

I created no throwaway repositories.
