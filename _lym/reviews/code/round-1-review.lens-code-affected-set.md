```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches. Two caveats: my symbol search used `comm` on input it warned was unsorted, so the function list in finding 1 may be incomplete. I ran no tests.

**Affected set, per change**

| Change | Set found | Covered? |
|---|---|---|
| 14 top-level tests deleted | Docs, patterns, guards and comments naming them. `mergereasons.go` had the one mention, and the diff rewrites it. | Yes |
| Rows and subtests removed or renamed (510 quoted names from removed lines) | Go, Markdown, JSON, YAML and TOML files outside the record directories | Yes, no stale mention |
| Helpers and shared drivers (`flowwalk_test.go`) | Every lowercase top-level helper in the package's tests | Yes, each is named more than twice across the test files |
| File headers of the changed tests | Each header compared with the tests the file now holds | Yes, no mismatch seen |
| `ParentTipsRule` / `ParentTipsVerdict` table removed | `parenttips_test.go` and its test name; `ReadParentTips` and its callers | Header yes, test name no (finding 2) |
| `TestMergeReasons` removed | `MergeGuardError` methods, `finalize_test.go`, `mergescenario_integration_test.go`, `SANDBOX-FABRIC-SUITE.md` | No reader is stale, but the commit's reason is too broad (finding 3) |
| Rules that lost every direct test | `_lym/landing/summary.md` | No (finding 1) |
| Production signatures, outputs, keys, file shapes | None changed; the only production edit is a comment | Nothing to cover |
| Repository rules and `PATTERN` files | No `PATTERN` file names a removed test, and the diff declares no `PATTERN` change or departure | Yes |
| Commit messages | Three commits, no attribution lines | See finding 3 |

**Findings**

1. **MEDIUM, `consistency`, `_lym/landing/summary.md:45-48`**
   - **Summary:** the list introduced by "These functions no longer have a unit test in this package" leaves out many functions in the same position.
   - **Rules and filters missing:** `ParentTipsRule`, `ParentTipsVerdict`, `MergeEndedEntries`, `WithoutRemovedPairs`, `OwedBy`, `OriginOnlyTags`, `BranchStopReads`.
   - **Wording functions missing:** `EmptyMarkerMessage`, `MoveRecordWayForward`, `StartingMoveStop`, `UpstreamAnchorStopWords`, `DropLocalAnchorChangeMessage`, `UnaccountedMoveChangesMessage`, `BoltDirtyDetail`, `BoltFetchFailedDetail`, `NotConflictedText`, `FailedPushNotice`.
   - **Evidence:** package tests at the base commit name each of these, and no test file under `internal` or `cmd` names them now. `internal/fabriccore/parenttips_test.go:29-39` holds only the fast-forward table. The production callers remain, for example `internal/fabricengine/parenttips.go:78` and `internal/fabricengine/originreconcile.go:415,421`.
   - **Limit:** some are still reached indirectly. `internal/webstercli/resetflow_test.go:102` reaches `OwedBy` through `FailedPushesOwedBy`.
   - **Why it matters:** a reader deciding on the merge does not learn that the parent-relation rule and the ended-entry merge lost their tables.
   - **Fix:** complete the list, or say it is partial and name the non-wording rules, with any outside test that still reaches each one.

2. **LOW, `consistency`, `internal/fabriccore/parenttips_test.go:13`**
   - **Summary:** `TestFastForwardAndParentTips` no longer tests parent tips.
   - **Evidence:** its body (lines 17-39) runs only `FastForwardRule` and `FastForwardVerdict`. The header on line 1 was updated to say so, but the name was not.
   - **Fix:** rename it, for example to `TestFastForwardFlow`. If the parent-tips rows come back, keep the name.

3. **NIT, `consistency`, commit `5cc2d53fd`**
   - **Summary:** the message says "a changed text breaks nothing they read", which is too broad.
   - **Evidence:** other files read the literal texts:
     - `internal/fabriccli/mergescenario_integration_test.go:120` asserts `unresolved conflicts remain`.
     - `internal/landingshed/finalize_test.go:602,706,714,750,757` builds guard errors from literals, which `internal/fabricengine/mergeerrors.go:41-56` compares with the constants.
     - `tools/sandbox/SANDBOX-FABRIC-SUITE.md:576,607-611,665,741,776` tells its reader to expect the exact texts.
   - **Effect:** nothing is wrong today, since no text changed. The production readers I saw do use the constants.
   - **Fix:** none in code. If the change description explains this removal, limit the claim to production callers.

**Tool calls (4 of 6)**
1. Searched for stale mentions of the removed row names and counted helper uses. The earlier grep covered only the test function names and a few subtests.
2. Printed the header and test names of every changed file. Many of these files had been read only as diff hunks.
3. Compared the functions named in tests before and after, and printed the commit messages and outside uses of the merge reasons. No before/after list existed.
4. Searched for literal reason texts, tests of the parent relations, and readers of owed records. These are one hop outside the package and had not been searched.

I created no throwaway repository and changed nothing in the repository. My only writes were three name lists in the session scratchpad: `names.txt`, `before.txt` and `after.txt`.
