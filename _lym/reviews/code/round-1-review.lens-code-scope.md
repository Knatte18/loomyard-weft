```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points and the three added entries, and report scope findings only.

**Changes, each with its decision**

| # | Change | Traces to |
|---|---|---|
| 1 | `push.go`: `Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed` and its error type are gone | Goal, Delivers |
| 2 | `pushSleep` and its one user, `TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases`, are gone | Goal, Delivers (`pushSleep`); see finding 2 |
| 3 | The tests of the dead push code are gone (`TestPushCoalesced`, `TestPush_NoRemoteConfigured_SurfacesGitError`, the `Push` steps of `TestPush`) | Goal, Takes |
| 4 | `TestPushLockPath_InGitDirAndCreatedThereByPushCoalesced` is dropped | Goal, Takes ("rewrite it over PushRebaseFree or drop it under D2") |
| 5 | `childBodies` in `testmain_test.go` is gone | Goal, Takes |
| 6 | Fixtures publish through `PushRebaseFree` in the delete, fetch, pull, lock and replay tests | Goal, Delivers |
| 7 | `fixtures_test.go` is new, and the file comments that located fixtures elsewhere are edited | Goal, Delivers; the comments are forced by it |
| 8 | `historywrites_integration_test.go` uses `commitAt` in place of `commitApart` | Forced by 7 |
| 9 | `cmd/lym/gitrepoboundary_test.go`: the pinned entry and the comment are gone | Goal, Delivers |
| 10 | `doc.go`, the `PushLock` comments, `bolt.go` and `index.go` are reworded | Forced by 1 (stale mentions) |
| 11 | Reads flow: history, first-parent, report, blob, ancestry, URL, config and worktree reads move into `TestGitReads`, and their narrow tests go | Goal, Takes and Delivers |
| 12 | Parity flow: unborn HEAD, linked worktree and repack, with `TestCurrentSHA` and the read steps of `TestCommitAndReadPrimitives` gone | Goal, Takes |
| 13 | Tree stream flow | Goal, Takes |
| 14 | The cache-count steps are gone, and `indexBuilds` and `reindexCount` with them | Goal, Takes; the fields are forced by `PATTERN-test-only-code` |
| 15 | `TestUpstreamSHA` absorbs `TestHasUnpulled`, and `TestRemoteFetchRefspecs` is reshaped; both keep their names | Goal, Takes |
| 16 | `TestInvalidRevisionsAreRefusedBeforeGitRuns` is new and replaces the per-method refusal tests | Goal ("per-operation read tests are gone") and added entry 3; D8 names the tier0 table |
| 17 | `TestMergeResolveSHA` is deleted | None; see finding 1 |
| 18 | `TestLandedPush_LeavesTraceLine` is deleted | None; see finding 1 |

**Decisions, each with the changes that build it**

- Goal, dead push code gone with its tests: 1 to 5.
- Goal, fixtures through `PushRebaseFree` and in one file: 6 to 8. The helpers left in other files that I checked, such as `requireUpstreamState`, serve one file.
- Goal, `gitrepoboundary_test.go`: 9.
- Goal, three broad flows and no per-operation read tests: 11 to 13, 15 and 16.
- Goal, `TestCurrentSHA` and the cache-count steps: 12 and 14.
- Goal, named tests keep their names, and `TestObjectStore_ReleaseReturnsPackIndexMemory` stays: all five are present at HEAD.
- Goal, Exports, no production symbol added: holds in the production diff.
- Added entry 1 (approval and the wait on the study): needs no change in the diff.
- Added entry 2 (G1 with G2 in one part): the whole diff.
- Added entry 3 (fifth risk, refusals judged per verb): 16. It is incomplete for one deletion; see finding 2.

The `CodeHasOrigin` and `SeedDropped` clauses of D9 belong to `internal/fabriccore`, and this diff rightly leaves them.

**Findings**

1. **LOW, `scope`, `internal/gitrepo/pushbranch_integration_test.go:1`** (also `internal/gitrepo/merge_integration_test.go`, after `TestMergePrimitives`)
   - **Summary:** The diff deletes `TestLandedPush_LeavesTraceLine` and `TestMergeResolveSHA`, which this part's board entry does not take.
   - **Evidence:** `_lym/discussion/decision-record.md`, `## Goal`, takes from D8 the three read-side flows, "the removal of the tests of the dead push code, and the fate of TestCurrentSHA and the cache-count steps". Of D8's "Goes" list, neither test is named there.
   - Neither tests dead code. Each used `Push` only to publish a fixture, which `PushRebaseFree` could do. One covers landed pushes and deletes, the other a read in the merge file, so by D11's table they fall to G3 ("local writes, push and fetch, lock").
   - D8 does condemn both tests, so the end state is agreed. Only the part is wrong.
   - `_lym/landing/summary.md` lists both under "Covered by nothing, because a fault there is cheap", without saying they lie outside the part.
   - **Fix:** say in the change description that both were taken early from D8's list, or restore them over `PushRebaseFree` for G3.

2. **LOW, `scope`, `internal/gitrepo/pushretry_integration_test.go:91`**
   - **Summary:** The deleted exhausted-retry test had a row for live code, `PushRebaseFree`, and the change description gives the wrong reason for dropping it.
   - **Evidence:** the removed table drove both `Push` and `PushRebaseFree`. It asserted `ErrPushRetriesExhausted` and never `ErrPushRejected`. `_lym/landing/summary.md` puts the test under "Covered by nothing, because the code is gone", which is true of the `Push` row only.
   - Added entry 3 asks that, before a refusal test is deleted, the kept test driving "the same refusal through the same verb" is named, and it "wins over any fate the record gives a test under D2". No kept test drives an exhausted retry through a `Repo` push method. The retry tables call `PushWithRetry` directly.
   - The Goal requires `pushSleep` gone, so restoring the row would wait out the real backoff of about 7 seconds.
   - **Fix:** correct the description. State that `PushRebaseFree`'s mapping of an exhausted retry is now untested, and that this follows from removing `pushSleep`.

Outside my lens, and not checked: change 8 replaces separate author and committer dates with one date passed to `commitAt`. Another reviewer may want to confirm that `TestHistoryRewrites` still tells the two dates apart.

**Tool calls (6)**

1. The record's added entries, D11, constraints and the scope rubric: my context held only a summary of them.
2. The diff stat, commit messages and production diff: the compaction had dropped the hunks.
3. The record's Goal, D1, D2, D8, D9 and the change description: my context held only a summary.
4. The diff of the write, push and lock tests: the hunks were dropped, and the output was cut to a preview.
5. The saved output of call 4, added and removed lines only: to see what the preview cut. Its end, in the `replay_integration_test.go` hunk, was cut again.
6. Test helpers and top-level tests per file, and a search for deleted names: to check the "one helper file" and kept-name goal points.

I created no throwaway repository.
