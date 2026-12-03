```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for what reads, asserts or describes it outside the changed lines.

**Per change, the set found and whether it is covered**

1. **`reinterpret_integration_test.go` deleted; its contents moved to `testmain_integration_test.go`.**
   - The moved symbols are `fakeReinterpretationID`, `fakeMarkerRel` and `fakeRewrite`, and `registerFakeReinterpretation` is replaced by a TestMain install.
   - Every caller in the package uses the new location: `ensure_integration_test.go`, `accountletters_integration_test.go` and `ensure_crossmodule_integration_test.go`. Covered.
   - `docs/research/no-fake-other-modules/fabric-batten.md:81,83` still names `reinterpret_integration_test.go`. That file is a research report recording one point in time, which the prose rule exempts. PATTERN-research-preamble asks for an update only when a change acts on, declines or replaces a study, and this diff does none of those. Not a finding.
2. **`hubreconcile.SetReinterpretationModulesForTest` is now called once in TestMain and its restore is discarded.**
   - Its doc at `internal/hubreconcile/export_test.go:26-28` says "a test calling it must not run in parallel". TestMain runs before every test, so no parallel test races the swap. Covered.
3. **`fabricengine.InstallWorktreeSeam(heddleengine.Seam{})` is installed once for the binary.**
   - `TestEnsure_WithoutANotifierOrAWorkingSeam` swaps the seam and restores it through `t.Cleanup`, which brings back the previous seam (`internal/fabricengine/worktreeseam.go:32-35`). That test is not parallel.
   - The heddle-seam assertions in `accountletters_integration_test.go` and `ensure_crossmodule_integration_test.go` need no change. Covered.
4. **Deleted and renamed test functions.** Examples are `TestEnsure_FailedWalkNamesTheFileAndLeavesTheTreeAsItWas`, `TestEnsure_PairDirectoryDeletedIsSkippedAsRemoved`, `TestEnsure_HubWideWalkRendersAndCommitsTheHeddleOverview` and `TestEnsure_MidMergePairIsLeftAloneAndRetried`.
   - The only references outside the package are measurement reports under `docs/research/speed/`: `tier1-test-revision-2026-11-06/report.md:243`, `redundancy-candidates-survey-2026-11-16/report.md:176`, `test-time-measure-2026-11-27/report.md:179` and `redundancy-mutation-check-2026-11-16/report.md:53,86`, plus their data files.
   - Those are dated measurement records, exempt from staying current, and none is a study this diff acts on.
   - No PATTERN.md entry, `pattern/` background file or `docs/overview.md` line names these tests. Covered.
5. **`lastWriteCommitFiles` now returns `[]string` instead of `string`.**
   - Every caller (`ensure_integration_test.go:451,877,888`) uses `slices.Contains` on the new type, and the old `strings.Fields(lastWriteCommitFiles(...))` caller went with the deleted file. Covered.
6. **Tests moved to `errors_test.go` at tier 0, in package `hubreconcile`.**
   - They call `worktreeErrorFor` and `boardErrorFor` (`internal/hubreconcile/walk.go:583,596`), which already exist in production code. Production code is unchanged.
   - The tier-0 bars in `pattern/PATTERN-test-speed.md:114-127`: the file spawns nothing, and its only wait is an injected 50 ms `LockWait`, not a `time.Sleep`. Covered.
7. **The `unpushedHubWide.hub` field is removed.** It has no other reader in the package. Covered.
8. **Rule documents and declared PATTERN changes.**
   - No PATTERN.md entry or `pattern/` file describes the layout of hubreconcile's tests.
   - No PATTERN changes are declared for this round, so nothing needs to land.
9. **Commit messages and departures.**
   - Commit `b3285f451` says "five ran alone because they swapped process-wide state". At `39bd3bee8` there were exactly five non-parallel tier-1 tests:
     - `TestEnsureOrWarn_WarnsWithTheWayForward`
     - `TestEnsure_UnreachableBoardRemoteSkipsHubWideConfigAndLeavesStampAbsent`
     - `TestEnsure_UnpushedHubWideCommitOverAnUpstreamThatChangedTheSameFileLeavesStampAbsent`
     - `TestEnsure_RendersTheHeddleFileTargetsOfEveryWalkedWorktree`
     - `TestEnsure_Reinterpretation`
   - At HEAD, the only non-parallel tier-1 test is `TestEnsure_WithoutANotifierOrAWorkingSeam`, which matches the commit message and the change description.
   - No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. Whether removed assertions need a `Loosened-Check:` trailer belongs to the tests lens and the handler.

**Findings:** none. I found nothing outside the changed lines that the diff leaves wrong.

**Tool calls**
1. A grep across the repo's `.go`, `.md` and `.yaml` files for the removed test names, file name and helpers, plus the callers of `lastWriteCommitFiles` and `SetReinterpretationModulesForTest`, plus `export_test.go:25-50`. The manifest did not cover references outside the package or the swap helper's doc.
2. A grep of `pattern/`, `PATTERN.md`, `docs/*.md` and `internal/testkit` for "hubreconcile", plus yaml, txt and json files naming it. This was to find rule documents or allowlists that describe the package's tests.
3. The non-parallel tier-1 tests at `39bd3bee8`, to check the "five ran alone" claim in commit `b3285f451`.

I created no throwaway repositories.
