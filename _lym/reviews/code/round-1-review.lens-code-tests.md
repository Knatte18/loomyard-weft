```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: checking that each critical behaviour in the diff has a test that would catch its break, and that the new tests are not narrow cases a broad test could hold.

**Per critical behaviour, the test that pins it**

- **Deduping an episode kept at several refs by its strand:** `TestComputeSlugFixers` (`internal/reportengine/fixers_test.go:214-254`). Strands a and b sit in both the tag and the records branch, and the test wants `Episodes: 3`. This behaviour is not critical: the report is read-only, so a break here lands no code, loses no data and corrupts no record or run state.
- **The records branch, read after the tags, wins with the newer state of an episode:** `TestComputeSlugFixers`. Strand b is bare on the tag and dead with a timeout and a hand-back on the branch, and the test wants `Dead: 1, Timeouts: 1, HandedBack: 1`. Not critical either, for the same reason.
- **`--since` drops an episode by its spawn time, and a row left with no episode is omitted:** `TestComputeSlugFixers`. Episode d in the `Plan-Write` row is dropped, and no `Plan-Write` row comes back. Not critical.
- **A slug the caller does not name is not read:** `TestComputeSlugFixers`, through the `other` tag. Not critical.
- **A records file that does not decode becomes a finding naming the branch:** `TestComputeSlugFixers`, via `wantFindings` at `fixers_test.go:255-260`. Not critical.
- **`ComputeFixers` output is unchanged after it moved onto `readKeptFixers`:** the existing `TestComputeFixers` (`fixers_test.go`, which predates this diff) still drives it. Not critical.
- **The fixer section reaches the `lym gate report` envelope:** the rows of `TestGateReport` (`internal/gatecli/report_test.go:142-144`). Not critical.
- **`reportedSlugs` slug and since filtering:** the subtest "the fixer slugs are the kept records' named slugs, each once" (`report_test.go:148-166`). Not critical.
- **The hub wiring in `readSlugFixers` (`RecordsRepoRoot`, `TagRefs`, `BranchRefs`):** no test. It is not critical, so this is no finding.

Every behaviour the diff adds is in a read-only report. None of them lands wrong code, loses data or corrupts a record or run state, so no missing test is a finding.

**Findings**

1. **LOW, consistency.** Location: `internal/gatecli/report_test.go:148-166`. The new `reportedSlugs` subtest is a narrow per-helper table that repeats the slug and since filters `TestGateReport`'s main table already has. Those rows are "every group…", "a slug keeps only that slug's groups" (slug `s2`) and "a since drops a record started before it". The fix is to fold it into that table as a `wantSlugs` column and drop the separate subtest. The unnamed-slug record can join the shared `records` fixture, since a record with no slug also groups in the rows. Evidence: `report_test.go:115-117` (table rows) and `report_test.go:156-160` (subtest rows and the `unnamed` clone).

No throwaway repositories were created.

Tool calls: none. My context already held every file this lens needed.
