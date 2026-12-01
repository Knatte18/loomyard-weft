```yaml
lens: code-tests
outcome: reported
```

Task: as the code-tests lens, map each behaviour the diff adds or changes to the test row that pins it, and report any gaps.

**Per behaviour, the test that pins it**

- `FirstParentSHAs`: follows the first-parent chain only, newest first, and ends at the root. Pinned by `TestFirstParentReads/SHAsFollowTheMainLineOnly` (`internal/gitrepo/firstparentreads_integration_test.go:48`).
- `FirstParentPathCommits` behaviours, all pinned by rows of `TestFirstParentReads/PathCommits` (`firstparentreads_integration_test.go:56-80`):
  - a merge counts, a deletion counts, and a side commit never shows: row `AFileTakesTheMergeAndTheDeletion_NotTheSideCommit`;
  - a directory counts the changes under it: row `ADirectoryCountsTheChangesUnderIt`;
  - a root commit counts: row `TheRootCommitChangesEveryPathItHolds`;
  - a literal pathspec: row `AGlobIsMatchedLiterally`;
  - a never-touched path returns none: row `ANeverTouchedPathHasNone`.
- `FirstParentMessagesContaining`:
  - a case-sensitive match on the main line only, and the parse of one SHA and message record: pinned by `TestFirstParentReads/MessagesContainingMatchCaseAndTheMainLineOnly`.
  - the NUL pairing across more than one record: pinned one level up by `TestTrailerCommitsListsKeyCarriers`, which has two carriers (`internal/fabricengine/trailercommit_integration_test.go:63`).
  - "text that spans a line break matches nothing": no row. That is git's own grep behaviour, stated in a doc comment, so it is no gap.
- An invalid tip is refused with `ErrInvalidSHA` by all three reads: pinned by `TestFirstParentReads/AnInvalidTipIsRefused`.
- `TrailerCommits` on the grep-then-parse path:
  - values, code heads, positions, newest-first order and an unmarked commit excluded: pinned by `TestTrailerCommitsListsKeyCarriers`.
  - an unborn weft returns empty: pinned by its subtest `UnbornWeftIsEmpty`.
- `recordsFirstParentLine` / `firstParentPositions`: positions are pinned against `firstParentPosition` by `TestTrailerCommitsListsKeyCarriers` and `TestAnchoredFileFirstParentHistory/VersionsNewestFirstWithPositions`. The gaps of 1 and 2 are pinned there too (`committedfile_integration_test.go:70-72`).
- `AnchoredFileFirstParentHistory` on the git path:
  - versions, positions, a deletion skipped and no history returning empty: pinned by `TestAnchoredFileFirstParentHistory`, subtests `NoHistoryIsEmpty`, `VersionsNewestFirstWithPositions` and `DeletionCommitIsSkipped`.
  - uncommitted edits to the working copy never show: **none** (Finding 1).
- `recordHistory` reads the first-parent history once and cuts it at the newest replace: pinned by `TestRecordHistory_CutsAtTheNewestReplace` (`internal/loomcli/recordhistory_integration_test.go:94`). The uncut path, with no trailer for the record, has no integration row. It is pinned at unit level by the uncut rows of `TestRecordHistoryCut`.
- `recordHistoryFrom` as a pure function:
  - a cut versus the whole history, and which drops are reported: pinned by the rows of `TestRecordHistoryCut` (`internal/loomcli/recordhistory_test.go:38-131`).
  - the whole-history result is pinned only against an expected value the test computes the way the code does (Finding 2).
- The three methods pinned as CLI-bound: pinned by `TestGitrepoBoundary_PinnedRunCallSites` (`cmd/lym/gitrepoboundary_test.go:61-66`).
- The `sessionname_test.go` change: test-only isolation, with no production behaviour to pin.

**Findings**

1. MEDIUM, consistency, `internal/fabricengine/committedfile_integration_test.go:93` (removed subtest `HistoryHoldsCommittedVersions`).
   - The diff removes the assertion that a committed-history read leaves out an edited, uncommitted working copy.
   - No test still holds that assertion for the read that replaced it: `TestAnchoredFileFirstParentHistory` (`committedfile_integration_test.go:20-92`) never leaves an edited working copy before reading.
   - No commit in the range carries a `Loosened-Check:` trailer, per the commit log for `6273c5d..HEAD`.
   - The dropped-entry check relies on this behaviour.
   - Fix: add a step to `TestAnchoredFileFirstParentHistory` that writes an uncommitted edit to the probe, then asserts the versions are unchanged.

2. LOW, consistency, `internal/loomcli/recordhistory_test.go:111-116`.
   - The test builds `whole` with the same loop over `version.Data` that `recordHistoryFrom` uses (`internal/loomcli/projectrecord.go:126-130`).
   - It then decides `cut` and checks the uncut result by comparing against it, so the expected history is derived by the code's own formula.
   - For a cut row, a result that is not the whole history passes even if it is the wrong subset.
   - The later drop assertions only partly cover that.
   - Fix: give each row a literal `wantHistory` (for example `[]string{historyX}` for a cut, `[]string{historyX, historyWithE}` for an uncut row) and compare against it.

Tool calls:
- Read `committedfile_integration_test.go` lines 20–92 and grepped for the switched reads' test functions, because the manifest held the diff's hunks of that file but not the surviving `TestAnchoredFileFirstParentHistory` body.
- Read `trailercommit_integration_test.go` lines 55–140 and `recordhistory_integration_test.go`, because the summary names these tests as covering the switched reads, and the manifest did not hold them.
