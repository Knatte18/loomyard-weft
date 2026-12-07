```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, checking that each critical behaviour the diff adds has a test that would catch its break, and that the new tests are not redundant or narrow.

**Per critical behaviour, the test that pins it:**
- **The `driver` block in the template** (`sonnet[medium]` writer, `report_dir: docs/research`, drift off, one Code round with hard cap two, no fan, `opus[medium]` reviewer): pinned by `TestTemplateDarnOnlyProfiles`, row `runprofile.DriverProfile` (`internal/runprofile/runprofile_test.go:249`). The test compares the block's full settings maps, so a wrong writer or `report_dir` fails it.
- **`driver` among the shipped profile names, which a task can then name:** pinned by `TestLoad`'s no-file row (`internal/runprofile/runprofile_test.go:46`) and by `stepProfiles` and the unknown-profile refusal rows in `internal/boardcli/verbs_test.go:1197,1244,1283`.
- **The role guard admits a `driver` run's darn writer to make bench pairs** (it now gives a second profile write access on the real hub): pinned by the `AddFromDriverRun` row in `TestSandboxedRoleGuard` (`internal/fabriccli/roleguard_test.go:466`). This row covers remove and push too: the remove path (`benchPairVerb`) and the push path (`isBenchPairPath`) both decide through the same `benchPairAdmitted` call, `slices.Contains(benchPairProfiles, run.Profile)` (`roleguard.go:178`). Refusal of other profiles stays pinned by `RunOnAnotherProfile` and `WriterOnAnotherProfile`.
- **The refusal's way forward now names `research or driver`:** no test asserts the profile names, since the table checks only the `` `lym fabric add slug-b1` `` clause. This is a refusal's wording, so per the rubric it is no finding.
- **An existing hub gains `driver` on reconcile:** none in the diff. This is the generic seed-only reconcile path, which the diff does not change, so no finding.

**Narrow or redundant tests:** none. The diff adds one row to the existing broad bench-pair table and one row to the existing darn-only profiles table, and widens existing expectations in place. No new top-level test or subtest.

**Findings:** none.

Tool calls:
1. Grepped `internal/fabriccli/roleguard_test.go` for the profile uses and the `benchTaskWorktree` fixtures. My context held only the diff hunks of that test, not the full table.
2. Read `internal/fabriccli/roleguard_test.go:440-540`, the bench-pair add/remove and push tables, to see which rows cover the widened admission and what the way-forward assertion checks.

I created no throwaway repository.
