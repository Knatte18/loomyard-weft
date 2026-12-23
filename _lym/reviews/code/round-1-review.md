---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: internal/gitrepo/pushretry_test.go#TestPushWithRetry_RetriesOnlyRetryableRefusalsUpToTheBound
    origin: lens:code-scope
    summary: "No test holds any longer that a Repo push method reports an exhausted retry as ErrPushRetriesExhausted and not as ErrPushRejected; the deleted test drove PushRebaseFree, which is live code."
    fix: "In TestPushWithRetry_RetriesOnlyRetryableRefusalsUpToTheBound (package gitrepo, so mapPlainPushError is visible), add one assertion for the rows with wantExhausted true, before the wantErr checks: pass err through mapPlainPushError and fail unless the result matches ErrPushRetriesExhausted and does not match ErrPushRejected. The rows already use the stderr line `! [remote rejected] feat -> feat (failed)`, which holds the substring rejected, so the mapping would turn it into ErrPushRejected without its first branch. Add no new test and do not bring pushSleep back. PushRebaseFree, PushBranch and PushCommit all return mapPlainPushError's result, and the rejection and authentication steps of TestPush hold that PushRebaseFree uses it. Unverified: that the assertion fails when the ErrPushRetriesExhausted branch of mapPlainPushError is removed; remove it once, see the failure, and restore it."
  - id: F2
    severity: LOW
    class: scope
    location: internal/gitrepo/gogit_test.go#TestObjectStore_ReleaseReturnsPackIndexMemory
    origin: lens:code-affected-set
    summary: "The idle-store step of TestGoGit_StandaloneRepo is gone, and with it the check that a ref poll during the idle period does not postpone the release; the Loosened-Check trailer's reason about counters does not cover it."
    fix: "In the IdleStore row's release function, replace the single time.Sleep(objectCacheIdle) with time.Sleep(objectCacheIdle / 2), a repo.HeadDetached() call whose error is fatal, and a second time.Sleep(objectCacheIdle / 2), then keep synctest.Wait() and the later poll. Change the row's comment and the words `a store left idle on a fake clock and then polled for a ref` in the test's doc comment to say that the ref is polled during the idle period and after it. The deleted step had this same timing over HeadDetached. Unverified: that the row fails when a ref read re-arms the idle timer; make readGoGit do so once, see the failure, and restore it."
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md#Removed tests
    origin: handler
    summary: "The change description gives a wrong reason for one removed test, claims more for the new refusal table than it holds, and leaves out dropped steps that nothing replaces."
    fix: "Make four edits. (1) Move TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases out of `Covered by nothing, because the code is gone`: half of it drove PushRebaseFree, which stays. Say that the test went with the pushSleep field it needed, and that the retry table in pushretry_test.go now also checks how an exhausted retry is reported (true once F1 is applied). (2) Replace `It holds every refusal of a malformed revision by a read or by ResetHard in one table` with `It holds in one table the refusals of a malformed revision that the removed tests and steps checked`, since AddedFilesInCommits and the direct CommitContains, among others, are not in it. (3) Add to the dropped steps: eight concurrent readers of one handle and two readers sharing one index rebuild, both in TestGoGit_StandaloneRepo; WorktreeChangedFiles on a clean checkout; TrackedRootEntries on an empty index. Give the reason for each. (4) Say of TestLandedPush_LeavesTraceLine and TestMergeResolveSHA that they did not test the deleted push and only published through it. Use no term of the tooling that wrote the change."
  - id: F4
    severity: LOW
    class: consistency
    location: internal/gitrepo/push.go:55
    origin: lens:code-affected-set
    summary: "The comment on rebaseRetryTriggers still describes the deleted rebase recovery: it says the substrings mean the remote has commits this checkout lacks, which the comment on ErrPushRejected denies."
    fix: "Rewrite the comment to: `// rebaseRetryTriggers are the git-push stderr substrings that mark a push the remote rejected.` Keep the variable's name, because the decision record and the change description both name it as staying."
  - id: F5
    severity: LOW
    class: consistency
    location: internal/gitrepo/reset_test.go:1
    origin: handler
    summary: "Seven test files lost the blank line between the file comment and the package clause, so Go reads each file comment as the package's doc comment."
    fix: "Put one blank line between the file comment and `package gitrepo_test` in these files of internal/gitrepo: commitempty_integration_test.go, commitpathallowempty_integration_test.go, fetch_integration_test.go, merge_integration_test.go, pull_test.go, reset_test.go and stagetracked_integration_test.go."
  - id: F6
    severity: NIT
    class: consistency
    location: _lym/landing/summary.md#Merge danger
    origin: handler
    summary: "The blast radius is `package`, which does not name what breaks if the change is wrong."
    fix: "Change the line to `**Blast radius:** gitrepo`."
---

The production change is right: the deleted push code has no caller left, and the remaining push methods behave as before.
`go vet` passes on `internal/gitrepo` and `internal/fabricengine`.
The tests of `internal/gitrepo` pass at this head: 58 passed and 40 skipped in tier0, and all 252 passed in tier1.
The findings concern two checks that were lost with their tests, the change description, and comments.

The figures I could check hold.
The line counts are 9,020 to 8,900 for production and 9,301 to 6,632 for tests, and the top-level tests go from 78 to 47.
The gate's report gives 2,483 git calls after the change.
I did not confirm the 3,283 git calls before it.

### [MEDIUM] An exhausted push retry is no longer checked through the push methods

**Location:** `internal/gitrepo/pushretry_test.go`, `TestPushWithRetry_RetriesOnlyRetryableRefusalsUpToTheBound`
**Issue:** `mapPlainPushError` (`internal/gitrepo/push.go:235`) tests for `ErrPushRetriesExhausted` before it looks for a rejection line.
Without that branch, git's `[remote rejected]` line would turn an exhausted retry into `ErrPushRejected`.
`internal/fabricengine/executor.go` gives the two errors different outcomes, `OutcomeRetriesExhausted` and `OutcomeRejected`.
The deleted `TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases` held this for `PushRebaseFree`.
The remaining retry tests call `PushWithRetry` directly and never reach the mapping.
D8 lists the test as going, but the parent's added entry asks for a kept test of the same refusal through the same verb.
That entry also says that it "wins over any fate the record gives a test under D2".
An assertion in the existing table closes the gap without `pushSleep` and without waiting out the real delays.

### [LOW] No test polls a ref during the idle period

**Location:** `internal/gitrepo/gogit_test.go`, `TestObjectStore_ReleaseReturnsPackIndexMemory`
**Issue:** The deleted step polled a ref at half the idle time and checked that the store still released its objects on time.
The kept test sleeps through the whole period and polls only afterwards.
If a ref poll postponed the release, a process that polls while it waits would keep its pack index in memory, and no test would fail.
The trailer explains the removed steps with "the counters were written by production code and read only by these assertions".
This step read no counter.

### [LOW] The change description is wrong or silent about some removed checks

**Location:** `_lym/landing/summary.md`, `## Removed tests`
**Issue:** The exhausted-retry test stands under "Covered by nothing, because the code is gone", but it also drove `PushRebaseFree`.
The description says that the new table holds "every refusal of a malformed revision by a read or by `ResetHard`".
`AddedFilesInCommits` (`internal/gitrepo/gitrepo.go:436`) makes that refusal too and is not in the table.
Several dropped steps with no replacement are missing from the list of dropped steps.
`TestLandedPush_LeavesTraceLine` and `TestMergeResolveSHA` lie outside the parts of D8 that the board entry takes.
D8 itself lists both as going, so the deletions stand and only the description needs the note.

### [LOW] The comment on the rejection substrings describes the deleted recovery

**Location:** `internal/gitrepo/push.go:55`
**Issue:** The only remaining use, at `push.go:244`, picks the line that `ErrPushRejected` carries.
The comment says the substrings "mean the remote has commits this checkout lacks".
The comment on `ErrPushRejected` says "A rejection alone does not show that origin holds commits the branch lacks".

### [LOW] Seven file comments became package comments

**Location:** `internal/gitrepo/reset_test.go:1` and six more files
**Issue:** Each file had a blank line before `package gitrepo_test` at the review base, and the diff removed it along with the comment lines about fixtures.
`scribe:golang-comments` asks for that blank line on every file comment that is not the package's own.

### [NIT] The blast radius names nothing

**Location:** `_lym/landing/summary.md`, `## Merge danger`
**Issue:** The format asks for one word "naming what breaks if the change is wrong, such as a module".
`package` is a kind of thing, not a name.

## Rejected

- Restoring `TestLandedPush_LeavesTraceLine` and `TestMergeResolveSHA` (lens code-scope): D8 lists both as going, so restoring them would only have a later part delete them again. The note about them is in F3.
- Renaming `rebaseRetryTriggers` (lens code-affected-set): D9 names it as staying. F4 corrects its comment only.
- `TestHistoryRewrites` no longer telling author and committer dates apart (a doubt lens code-scope raised): `commitAt` dates the author one hour before the committer, as the old call did.
