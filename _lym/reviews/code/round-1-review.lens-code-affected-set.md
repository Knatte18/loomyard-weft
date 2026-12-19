```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch, and which of those the diff leaves wrong.

**Per change, the set found, covered or not**

1. **Deleted tier1 test functions and files, and new flow names.**
   - `pattern/PATTERN-pair-remote.md:202`: the flow and subtest path resolves to createflow's step `TheFourVerbsRefuseFromTheRecordsPrimeAndSeedNothingThere`, which asserts the records-sibling refusal. Covered.
   - `internal/battencli/wire_test.go:781`: the comment still names the deleted `TestBattenIntegration_Rows`. Not covered (F2).
   - `docs/benchmarks/test-suite-timing.md` and `docs/benchmarks/test-redundancy.md` still name deleted tests. These are measurement and generated reports, so the prose rule exempts them. Covered.
   - `docs/research/test-git-call-sources.md` (lines 24, 160–208) names old tests in the study body. The study rule asks a change to leave the body as it was. Covered.
   - `docs/research/no-fake-other-modules/fabric-batten.md:96-118`: the inventory's "Test files" column names deleted files (`records_`, `lifecycle_`, `teardownpush_`, `accountpick_integration_test.go`, `readopt_`, `beamfork_`, `beamguard_`). It is a point-in-time research report that this change does not act on, so this is no finding. I mention it for the handler only.
   - Guard allowlists and `cmd/lym` naming deleted battencli test files: `git grep` found none. Covered.
   - The `//testtiming:keep` marker moved with the start-cost step to `TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun`, and its reason still holds. Covered.
2. **Templates folded or removed (`subjectHub`, `alphaBetaHub`, `gonePairHub`, `leftoverHub`, `beamOnlyHub`) and helpers moved to `flowrig_integration_test.go`.**
   - No reference to a removed template is left in `internal/battencli`. The same names in `beamcli`, `fabriccli` and `boardengine` are those packages' own templates.
   - Remaining callers such as `landpull_integration_test.go` (`copyHub`) resolve.
   - Helper definitions kept elsewhere: `holdLock` (`dobbynotice_test.go:698`), `holdNothing` and `countingHold` (`run_test.go:42,46`), `fakeOwners`, `writeCleanupFile`, `statusJSON`, `battenVerbCommand`, `pairPushCounts`.
   - The darn-write gate at 13:08:57 passed 1522 tests on HEAD, so nothing is duplicated or undefined. Covered.
3. **Process-global seams the flows install, judged against PATTERN-test-isolation's Hub fixtures rule.**
   - createflow takes its copy before `InstallWorktreeSeam`; beamflow takes its copies before `InstallReplay`; readoptflow installs inside the steps after its copy. All fit the rule.
   - cancelflow installs before it copies. Not covered (F1).
4. **Docs entries for the study, judged against PATTERN-research-preamble.** The preamble and the index entry both change in the same diff and agree with each other. Their content claims no after figure was measured, which the verify gate's record contradicts. Not covered (F3).
5. **`wire_seams_test.go` adds `XDG_STATE_HOME`.** The test was already serial, and its comment names the state it moves. Covered.
6. **Commit messages and trailers.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is in the range, and the task is no bug fix, so none is required. The template-fold claims in 1ece4908d match the diff. Covered, except for the docs claim carried in F3.

**Findings**

- **F1. BLOCKING, design.** `internal/battencli/cancelflow_integration_test.go`, `TestBattenCancelFlowAcrossEveryRunShapeOverOneHub` (diff 006, lines 135–136). The test calls `boardkit.InstallReplay(t)` before `copyRegistered(t, &threePairHub)`.
  - PATTERN-test-isolation says: "A test that installs a process-global seam takes its copies before installing it."
  - `InstallReplay` is a once-per-process registration of Bolt replayers that is never restored (`internal/testkit/boardkit/boardkit.go:23-36`).
  - The deleted `cancel_integration_test.go` had the same order, but this is new code in a new file.
  - Evidence: `pattern/PATTERN-test-isolation.md`, Hub fixtures section; `boardkit.go:25-35`.
  - Fix: swap the two lines.
- **F2. LOW, consistency.** `internal/battencli/wire_test.go:781`. The comment says the present case "lives at the integration tier (TestBattenIntegration_Rows)". The diff deleted that test; the present case is now in `TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun` (the `TaskWorktreeSeams` and `CreateRowIsIdempotent` steps).
  - Evidence: `wire_test.go:781`, read through sed.
- **F3. MEDIUM, consistency.** `docs/research/test-git-call-sources.md:27-29` and `docs/research/README.md:598`. Both add "with no after figure measured in that change".
  - The parent's `Added after Discussion` entry says to take the after figure from the verify gate's record.
  - That record exists: `lym gate report --slug battencli-broad-flow-tests` gives `internal/battencli` tier 1 `git_calls: 5436`. It was measured at 2026-12-19T13:08:57, at the start of the darn-write call on HEAD, after the last commit at 13:06:04. The baseline is 8476, from runs of the same tier1 tests, since the package has no tier2 test.
  - The preamble and index outcome therefore misstate what landed. With the figure they would read as a fall of about 36%.
  - Evidence: gate report `package_costs` output and the commit times from `git log`.

Throwaway repositories created: none.

Tool calls:
1. grep of `docs/research/no-fake-other-modules`, `pattern/`, `PATTERN.md`, `cmd/lym` and `internal/battencli` for deleted file names, because the manifest's grep searched test names, not file basenames.
2. `git grep` outside the docs for deleted battencli file names, plus the inventory's header, to see if any guard allowlist or rule document names them.
3. Read of `boardkit.InstallReplay`, to confirm it is a process-global once-only registration.
