```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens of round 1, which checks which tests pin each critical behaviour the diff adds.

**Critical behaviour → the test that pins it**

1. **Finalize copies the change description into the kept directory on an empty landing, and only then.** Pinned by `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty`.
   - The `NoPathChanged` row checks the kept file holds the same bytes as `deps.DescriptionPath`, a fixture file rather than output of the code under test.
   - The `APathChanged`, `ThePathReadFails` and `NoMergedHeadHeld` rows check that no copy is made.
   - Evidence: `internal/landingshed/finalize_test.go:590-600`.
2. **The queue `landHeld` and batch landing paths make the copy.** These go through the same `recordLanding`, which is pinned above. Each path is a single case, so this is no finding.
3. **Dobby owes the empty-landing line when `beam.land_notice` reads off, and sends it once.** Pinned by `AnEmptyLandingTellsTheOrchWithTheNoticeOff`, whose third tick pins that the line goes out once.
   - Evidence: `internal/dobbyengine/landnotice_test.go:95`.
4. **Dobby owes the empty-landing line when the setting was never read ahead of Land.** Pinned by `AnEmptyLandingNeverReadAheadOfLandTellsTheOrch`.
   - Evidence: `internal/dobbyengine/landnotice_test.go:96`.
   - Rows 3 and 4 need different lookup fixtures (reads off, and lookup always fails), so one row cannot hold both. They mirror the existing motif pair at `landnotice_test.go:113-115`. Not a narrow-test finding.
5. **The line names the kept path.** Pinned by `emptyLandingKeptLine` in the two rows above. The line without a kept path is still pinned by `EmptyLandingIsFlagged`.
6. **The empty-landing line is classed as a hand-back, never batched.** No test pins it.
   - A batched line still reaches the orch in the report, so a break loses no data and corrupts no record. Not critical, so no finding.
7. **`battencli` sets `KeptDescription` when `landed.EmptyDiff` is set.** No test pins it.
   - A break drops only the path from the notice; the copy is still kept. Not critical, so no finding.
8. **`keepDescription`'s failure paths** (description missing, write fails) only log a warning. Each is a single case, so no finding.

**Findings:** none.

Tool calls:
1. Read `landnotice_test.go` 40-175 and `finalize_test.go` 551-600, and grepped `battencli` tests. My context had only the diff hunks of these tests, not their row harness and fixtures.

I created no throwaway repository.
