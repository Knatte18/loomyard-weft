```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens, covering what the diff forces outside the lines it touches. The production code is unchanged, so the affected set is test fixtures, test comments, docs and rule documents.

**Set per change**

1. **`scopesHub.reset` restores the prime only when `primeChanged` is set.**
   - `newScopesHub` has three users: `TestGateTest_ScopeFlows`, `TestGateTest_FailureAndObserverFlows` and the budget flow in `budget_integration_test.go`.
   - In `scopes_integration_test.go`, the only direct uses of `f.prime` are gate calls and paths. Every write to the prime goes through `commitOnPrime` or `editPrime`. Covered.
   - The budget flow commits to the prime directly (`budget_integration_test.go:265-275`). It never calls `step` or `reset`, so no later step sees the commit. Covered.
   - The `reset` doc comment and the `primeChanged` field comment match the code. Covered.
2. **Scope steps removed or folded.**
   - No doc, pattern file or stencil names a removed step.
   - The docs that name `TestGateTest_ScopeFlows` are dated measurement reports (`gatecli-task-gate-remeasure-2026-12-10.md`, `test-speed-remeasure-2026-12-07/report.md`). They need no update.
   - The file header and the `TestGateTest_ScopeFlows` comment still hold. Covered.
3. **`localStarted` replaced by `localMarker`.**
   - No reference to the old name is left.
   - Every `besideFarm` row sets a scripted `farm`, so no live-farm row gets the marker piece. Covered.
4. **`cleanRepo` and `fallbackCleanRepo`.**
   - `runFallbackCase` is called from `TestFallbacksOverAScriptedFarm` and from `TestFarmLeaseFlowsOnOneLiveFarm` (`farmrun_integration_linux_test.go:1313-1328`). Both are parallel in one binary, and `sync.Once` serves both.
   - `lymtemp.MkdirTemp` is what `pattern/PATTERN-lym-files.md` ("Temp root") asks for, and `testmain.Main` removes the run directory. The comment is true. Covered.
5. **Red-first and inert-carry tables share one hub or repository.**
   - The fixture methods in `rig_test.go` have no other changed caller.
   - The file headers are updated.
   - Each table has the "not parallel" comment that `PATTERN-test-speed`, "Tests run in parallel", asks for. Covered.
6. **Detached-runner and `BuildWorktree` steps on the shared hub.**
   - The `hubgeom` import is gone and no use of it is left in the file.
   - The flow's doc comment is updated.
   - `BuildWorktree` is the last step, so the `source.txt` it leaves reaches no later step. Covered.
7. **Package cost and counts.**
   - `docs/benchmarks/*` and `docs/research/git-call-census.md` quote figures for `gatecli`. The two benchmark files that hold most of them say they are dated reports that go stale, so none has to change.
8. **`docs/research` outcome.**
   - The report preamble and the index entry are both updated, as `PATTERN-research-preamble` asks. The status stays `acted-on`, and the other fields are untouched.
   - Covered, except for the line rule in finding 1.
9. **PATTERN and commit trailers.**
   - The directive declares no PATTERN change, and the range has no `Pattern-Departure:` trailer, so nothing is missing.
   - The diff changes no stencil.

**Findings**

1. **NIT, `consistency`, `docs/research/README.md:647`.** The changed line holds two clauses joined by a semicolon, each with its own subject.
   - It reads "the live flows … under the same rule; the two rows that close W10 … are still to be added."
   - It is about 170 characters. The `scribe:prose` line rules ask for a break after such a semicolon and a limit of 120 characters.
   - The same edit in `docs/research/test-cut-fault-study.md:13-14` breaks correctly.
   - Fix: put "the two rows that close W10 …" on its own line.
   - Evidence: `001-docs-research.diff`, the added line of the README hunk.

I have no other findings.

**Tool calls**

1. Users of `newScopesHub`, `f.prime`, `localStarted` and `newScenarioHub`, plus the live-farm caller of the fallback rows. My context had only their line numbers.
2. A repository-wide search for the changed test and file names in docs and rules. My context had only a list of files that mention the package.
3. A search of three pattern files for rules on shared fixtures and temp directories. `PATTERN-test-speed` and `PATTERN-test-isolation` were cut off in my context, and `PATTERN-lym-files` was not read.
4. The budget flow in `budget_integration_test.go`, which writes to the prime directly. It was not in the manifest.
5. The pattern sections call 3 pointed to, and the full `PATTERN-research-preamble`. That output was cut off in my context.
6. Quoted `gatecli` figures in the benchmark docs, the overview and the git-call census. They were not in the manifest.

I created no throwaway repository.
