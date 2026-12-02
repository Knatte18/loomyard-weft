```yaml
lens: code-tests
outcome: reported
```

Task: lens code-tests — per behaviour the diff adds or changes, the test that pins it, or none.

**Per-behaviour list**

Kept directory (card 1)
- Status commit stages the kept dir: `TestStatusCommitPathspec` "kept file" row (`wiring_commitstatus_test.go`). Pinned.
- Kept files are not counted as dirty paths: `TestPathsOutsideRunRecords` (`config_test.go`), including the `.tmp-1` path. Pinned.
- `commitRunStatus` stages the kept dir: `TestFinalize_IndexRowOverRealParents` checks the row in the records HEAD commit. Pinned.
- The exclude line keeps `.tmp-*` out of commits: `TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent` checks the seeded lines, and `TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor` checks no `.tmp-` is tracked and `asks.json` is. Pinned.
- `lym report` convergence ignores the kept dir: `TestReadSegments_CodeSubdirAndItsArchivedGeneration` now holds `keptFiles()`. Pinned.

Parent-ask copies (card 3)
- Report copies are written before the record copy, and a blocked copy fails the update: `TestParentAsks_KeptCopies` "blocked report copy". It asserts the record copy stays open, which would fail if the order were reversed. Pinned.
- Seeding a deleted live record from the copy, with numbering continuing and the copy intact: `TestParentAsks_KeptCopies` "deleted live record is seeded". Pinned.
- Settle succeeds after the live record and live report are deleted: `TestParentAsks_KeptCopies` "settle after deleted". Pinned.
- The record copy equals the live record across two processes: `TestParentAsks_KeptCopiesAcrossProcesses`. Pinned.
- Seeded reports are rewritten to the live path: the `Report == files.ReportPath(1)` assertion in the seed row. Pinned.
- An unchanged ask that still writes the seeded record (`errParentAskUnchanged` branch): no direct row. It is reached only through `seedParentAsks`, which the seed row covers. Pinned indirectly.
- Older `parent-review/round-*` directories still decode in `reportengine`: unchanged code, no new test. Not a gap.

Landing fixer reports (card 4)
- Every fixer turn is copied before re-prompt or halt, with distinct sequence numbers: `TestFixerRun_Outcomes` `wantKept` row, two turns. Pinned.
- The sequence is the next free number per row, entry and kind, with no overwrite after a given-back turn or a removed attempt record: the "given-back turn and removed attempt record" subtest. Pinned.
- Fix review reports are copied whatever the verdict, giving two for reject-then-approve: `TestFinalize_GateAndFixer` asserts `fix-review-1` and `fix-review-2`. Pinned.
- The unchanged-report skip in `keepLandingReport` (same mtime and size): no row where a turn reaches `judge` twice with the same report. **None.** A break would write duplicate copies. It is not data loss, so the gap is LOW at most and not worth a finding.

Pull request merge returns the SHA (card 5)
- `Client.Merge` returns the SHA and returns "" on a refusal or failure: `TestClient_Calls` `sha != "m"`, `sha != ""`. Pinned.
- Finalize records GitHub's SHA: `ALandingThroughThePullRequest...` (landingshed unit) and `ATrailLandingThroughItsPullRequest...` (loomcli tier1). Pinned.

`FindLanding` and `CommitTime` (card 6)
- The merge-commit landing, the squash landing with a commit on top, no net change, never merged, and the committer time in UTC: `TestFindLanding`, four rows. Pinned.
- An empty-history or `oldestFirst[0]` edge: no row. The slice always holds at least the merge-base side, so no test is needed.

Landing record and kept tip (card 7)
- A kept tip that survives a resume (merge commit, up-to-date task head, parent holds the tip) and one that moves after a fixer commit: `TheKeptTipFollowsTheMergeIns...`, four rows. Pinned.
- Resume after a hand squash and a gate halt names the squash: `AHandSquashAfterAMergeInHaltedOnItsGate...` (loomcli tier1). Pinned.
- The landing commit is read back from the record only when the parent holds it, and is otherwise replaced by the search: the `AnUpToDateSecondCall...` and `ARecordedCommitTheParentNoLongerHolds...` rows. Pinned.
- No net change gives no commit and no time with a reason: the unit row and the tier1 `ATaskWhoseCommitsLeaveNoNetChange...` row. Pinned.
- A byte-identical row on resume, also after another run landed: unit `AnUpToDateSecondCall...` and tier1 `AResumeAfterAnotherRunLanded...`. Pinned.
- A resumed merge that makes a new commit records it: `AResumeWhoseMergeMakesANewCommit...`. Pinned.
- A hand merge with another run's commit on top, an adopter-first squash, and the batch chain commit: tier1 rows. Pinned.
- The beam URL: `ABeamLandingHoldsTheBeamsPullRequestURL`. Pinned.
- No row when the run ends before the hand-off: `AnEndBeforeTheHandOffWritesNoRow`. Pinned.
- The queue `landHeld` own commit: `AHeldLandingWhoseQueueEntryNamesItsOwnCommit...` and the batch row. Pinned.
- `keptRecordFailure` (a write failure fails the call as a stop naming resume): **none.** There is no row where a kept write fails. Per the economy rule, a refusal-path gap for a single case is no finding.
- `driftVerdictWord`: `TestDriftVerdictWord`. Pinned. Redundancy note: this is a narrow per-helper test, but it is a pure table, cheap and not covered elsewhere.
- `keptRecordPaths` and `indexRowBase` board and drift reads: the tier1 `wantRow` asserts `KeptRecords` and handle/title. Pinned. `DriftVerdict` is empty in the tier1 rows, so only the word function is pinned.
- Landing record and index row read/write, with an unknown key accepted: `TestLandingRecords`. Pinned.

Tree entries (card 8)
- `TreeEntriesUnderDirAtRevision` kinds, an absent dir and an invalid revision: the `blobread_integration_test` row. Pinned.

`lym report landed` (card 9)
- Listing order (row first, then tag time), derived versus not landed, a partial run's reason, and a bad row: `TestListLanded`. Pinned.
- Extract skips a symlink or submodule, keeps the executable bit, and cleans up on a failed read, with an existing empty dir left as it was: `TestExtractLanded`. Pinned.
- Extract refusals (non-empty, symlink, file, no slug, foreign tag, leftover sibling including a symlink, cwd, cwd-holding, no slug flag): `TestLandedVerb` refusal table. Pinned.
- `--slug` shows full rows with the row-first order, and `--tag` selects: `TestLandedVerb`. Pinned.
- A failed rename after the empty `<dir>` was removed leaves `<dir>` absent, with a message: **none.** The `os.Rename` failure branch is hard to provoke. It is a documented bound, not data loss, so LOW at most. Not raised.
- The derived-landing join (`Compute` joined to `landingOf`): the `TestListLanded` first row asserts `commit: "L1"`. Pinned.

PATTERN and docs: static prose, exempt.

Test-economy observations (rubric "Test economy"):
- `TestParentAsks_KeptCopiesAcrossProcesses` (tier1, re-executed binary) overlaps the tier0 `TestParentAsks_KeptCopies` rows on copy equality. It adds a real second-process write, which is the criterion D3 names, so it is justified. No finding.
- `TestDriftVerdictWord`, `TestLandingRecords` and `TestFinalize_LandingRecordAndIndexRow` carry some overlap with the tier1 `TestFinalize_IndexRowOverRealParents`. The unit test covers scripted seams and the tier1 test covers real parents. The overlap is partial: the `AMergeThatCommits` unit row duplicates the `APlainLanding` tier1 row. At most a LOW redundancy.

**Findings**
1. LOW, consistency (test economy): `finalize_landingrecord_test.go` "AMergeThatCommitsNamesTheParentHeadAndItsTime" (line ~293) overlaps `finalize_index_row` tier1 "APlainLandingNamesItsCommit...". The unit row also asserts the landing record's `KeptTip` and the commit time, which the tier1 row does not assert byte for byte, so it is borderline. I do not recommend a change; this is recorded only as a possible redundancy.

No BLOCKING or MEDIUM gaps found. No uncovered critical behaviour (data loss, record corruption) was found.

Tool calls: none made, because the inherited context held every diff.
Throwaway repositories created: none.
