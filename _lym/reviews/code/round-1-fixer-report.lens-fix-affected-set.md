```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-premised finding.

**Left unchecked**
- F1: whether every kept test of the concern has a stated rule in the commit message.
- F4: other assertions lost with deleted tests.
- Sixth call: its output was truncated, and I had no calls left to open the rest. The unseen part holds the other references to removed names and the base-versus-head comparison of the cited lines.

**Findings**

1. **MEDIUM: F8's trailers miss base tests removed earlier in the range**
   - **Changed text:** the `Loosened-Check:` block of commit `7d4e68fee`.
   - **What is wrong:** these base tests no longer exist at HEAD, and no commit in `19878881c..HEAD` has a `Loosened-Check:` line naming them:
     - from `3da4e2947` (card 3): `TestRemove_DirtyRefusalLeavesPairIntact`, `TestRemove_ForceStillArchives`, `TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown`, `TestRemove_PendingRecordsAreCommittedAndArchivedOnce`, `TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk`, `TestRemove_WarpStatusProbeFailurePushesNoTag`;
     - `TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag` (card 7);
     - `TestFailedRemoteSteps_DiscardTagPushNamesTheHubsArchiveNamespace` (card 1).
   - **Evidence:** a comparison of `func Test` names at base and HEAD against the range's log. `TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination` also showed up, but it is only F15's rename and needs no line.
   - **Why it is the same set:** the review named only cards 4 to 6, but its premise, removed base tests without a trailer, covers these too. Some may need no line because another file holds the same assertion no looser. The card 3 ones held by tier0 rows over made-up facts are the case F8 says does need one.

2. **LOW: F17's stale line citations have siblings**
   - **Changed text:** `internal/fabricengine/livestate_verbs_test.go`. Only the `prune.go:206-224` citation was fixed.
   - **What is wrong:** the same file still cites `prune.go:264` as Prune's gate call (lines 255, 256 and 528) and `cleanup.go:283` as Cleanup's `deleteBranch` call (lines 218 to 221).
   - **Evidence:** at HEAD, `prune.go`'s `removeGitWorktree` and `removePath` calls sit well above line 264. `cleanup.go:283` is inside `liveWarpBranchSet`, and `deleteBranch(rec, req)` is near line 428. Dropping the line numbers fixes all of them.

**Not a finding:** for F2, `remove.go:202` still builds `errors.New(snapshot.ReadFailures[0].Detail)`. The reads of `Removal` are all local git, so they cannot be classed as transport failures.

**Extra tool calls**
1. Grep for errors rebuilt from `ReadFailures` in the engine: my context did not show every engine file.
2. Base-versus-HEAD test names against trailers: base test lists were not in context. The sort locale made this run unreliable.
3. `git grep` for removed names: references outside the files read. It failed on a bad pathspec.
4. Grep for `file.go:line` citations: most of `livestate_verbs_test.go` was not in context.
5. Grep for phase handling in the other core walks: to confirm F14's siblings. The `Removal` and settle walks fail on a wrong lock phase through the rule itself, so I raise nothing.
6. Rerun of calls 2 and 3 with the C locale, plus the base and head cited lines: needed after calls 2 and 3 failed. Output truncated as noted above.
