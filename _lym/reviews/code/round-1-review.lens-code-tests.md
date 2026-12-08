```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, covering the tests of the diff, its critical behaviours and test economy.

**Critical behaviours and the tests that pin them**

- **`RecordsArchiveTags` lists a tag that housekeeping dropped locally but origin keeps.** Pinned by `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote` (`internal/fabricengine/broadflows_test.go`, the block that sets `wantListed`). It checks `expiredPushed` with its commit and its 2020-01-01 date.
- **An origin-only tag's commit is fetched and dated by its commit.** Pinned by the same test: the `originOnly` row asserts the commit and the 2020-01-03 date. `repo.Log` can read that date only after the fetch.
- **The fetch writes no local tag**, which would keep fetched objects reachable and undo compaction. Pinned by the same test, through `refAt(..., "refs/tags/"+originOnly) == ""`.
- **The slug filter keeps other slugs' tags out.** Pinned by the same test: `archive/expired-unpushed/1` stays local, and the length check would fail if the filter let it through.
- **Tags are ordered by committer time.** Pinned by the same test's indexed comparison.
- **`reportengine.Open`, `readSlugFixers` and a store with no origin** have no test. `reportengine` tests run on fakes and never call `Open`, and no test reaches `readSlugFixers`. A break here would drop runs from a report or fail it, but it lands no wrong code, loses no data and corrupts no record or run state. Under this lens's rule that is not critical, so it is no finding.

**Test economy**

- The diff adds no new top-level test. The new checks extend the existing broad flow test, which already builds the housekeeping state they need, so no narrow test should be merged anywhere.
- The `tagDatedCommit` signature change is a fixture change only. It gives the test a way to make a commit that only origin holds.
- No assertion is loosened, none is tautological, and none checks static prose. The expected SHAs come from the fixture's own commits and the dates are literals.

**Findings:** none.

**Tool calls**

1. Searched the test files for `reportengine.Open`, `readSlugFixers`, `RecordsArchiveTags` and origin set-up in `reportengine` tests. My context did not show which tests reach those call paths.

I created no throwaway repository.
