---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gitrepo/invalidargs_test.go:73
    summary: No test drives a leased branch or tag deletion with an empty lease, a W row D8 lists as one that must survive, and DeleteRemoteTagsLeased has no test of its invalid-lease refusal at all.
    fix: "In the table of TestInvalidRevisionsAreRefusedBeforeGitRuns, after the DeleteRemoteBranchLeased row, add three rows. (1) \"DeleteRemoteBranchLeased of an empty lease\", a func(string) error returning repo.DeleteRemoteBranchLeased(\"origin\", \"main\", \"\", RefNamespace{}). (2) \"DeleteRemoteTagsLeased\", a func(bad string) error returning repo.DeleteRemoteTagsLeased(\"origin\", []TagLease{{Name: \"tag\", Expect: bad}}, RefNamespace{})[0]. (3) \"DeleteRemoteTagsLeased of an empty lease\", the same call with Expect \"\". The file is in package gitrepo, so TagLease needs no qualifier. DeleteRemoteTagsLeased resolves the push destination before it checks the lease, but it answers ErrInvalidSHA first for an invalid Expect. Unverified: that this resolve starts no process on a directory that is no repository, which a tier0 test needs; I read resolvePushDestination, not readGoGit's open path."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gitrepo/localwrites_integration_test.go:26
    summary: The Loosened-Check trailers of commit 5e85ab742 name reasons such as "wording" or "a break answers an error", not measured causes, for removals the answer key asks for.
    fix: Leave the removals in place and defer this finding to the run's parent. D2 licenses dropping these assertions unreplaced, and no figure reachable from the branch names a measured cause, so the parent accepts the reasons as they stand or names the checks to restore.
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/gitrepo/push_integration_test.go:393
    summary: When awaitQueuedPushes fails a pushRounds subtest, the round lock is never released, and the next subtest on the same clone can block on that lock instead of the failure being reported.
    fix: "In pushRounds, right after lock.AcquireWriteLock succeeds, register a t.Cleanup that releases held unless the body already did, guarded by a released flag set just before the body's own held.Release(). Also stop the row loop when a subtest fails: `if !t.Run(...) { return }`, as TestPushAndFetch does for its steps."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/remoterefslock_integration_test.go:48
    summary: A failure while the remote-refs lock is held leaves the lock, the waiting goroutines and the process-wide state HoldRemoteRefs takes held for the rest of the test binary.
    fix: "Add a released bool to heldCalls. In startUnderHeldLock, once held is built, register a t.Cleanup that calls held.release() when held.released is false. In releaseAndWait, set h.released = true before calling h.release(). The guard matters because the release function also undoes process-wide holds and must run once."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/remoterefslock_integration_test.go:96
    summary: awaitLanded never looks at the calls' results, so a push that fails before its transfer lands costs the full 30 seconds and is reported as a transfer blocked by the lock, with the push's own error never shown.
    fix: "Make awaitLanded a method of heldCalls, func (h *heldCalls) awaitLanded(t *testing.T, bareRemote string, want map[string]string), and call it as pushes.awaitLanded(...) in TestRemoteRefsLock. In its poll loop, before the deadline check, do a non-blocking receive from h.results; on a result, t.Fatalf with the call's name and error, saying it returned while the lock was held. Every call must wait for the lock to record its push, so any early result is a failure."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:23
    summary: "The change description gives 1,376 git calls after the change and says the count predates the last commit; the count on the current tree is 1,377."
    fix: "In the table, change the After cell of the git-call row from 1,376 to 1,377, and delete line 25, the sentence that opens \"The last count was measured before\". The figure comes from a fresh whole-package `lym gate test ./internal/gitrepo --no-carry --tier 1` run on HEAD 5e85ab742, started 2026-12-23T17:52:34+01:00, whose package_costs row carries the same measured second. If a later fix changes a tier1 test, measure again the same way and state that figure."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:79
    summary: The change description says the commit messages list every removed check, but several removed checks are in no trailer.
    fix: "Replace the sentence \"The commit messages list every removed check with its reason.\" with \"The commit messages give the reason for most removed checks.\" Then add these to the \"No longer checked\" list: the message of a CommitPathAllowEmpty commit, and that such a commit of an unchanged path has its parent's tree; the message and file content of a cherry-picked commit; that a hook rejection of UpdateRemoteBranchLeased without authentication wording is not reported as a lost lease; and concurrent first pushes from linked worktrees, which also write the upstream setting."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gitrepo/push_integration_test.go:38
    summary: The three new top-level tests carry doc comments, which scribe:code-quality rules out for test functions, while six step methods of pushClone have none, which it requires.
    fix: "Delete the doc comments of TestPushAndFetch (push_integration_test.go:38), TestLocalWrites (localwrites_integration_test.go:24-25) and TestRemoteRefsLock (remoterefslock_integration_test.go:117-118). Keep what a reader needs about step order as a comment inside the function, above its steps. Add a one-sentence doc comment, opening with the method's name, to firstPush (line 108), defaultDestinations (135), rejectedPush (196), leasedUpdates (243), remoteDeletes (266) and dropTracking (472) in push_integration_test.go."
---

I ran `lym gate test ./internal/gitrepo --no-carry --tier 1` on HEAD `5e85ab742`: 134 of 134 passed, with 1,377 git calls.
I made no trial breaks of the code, so whether a step fails on a break is judged from reading.

The focus questions, settled:

- **D8 rows.** Each listed row has a step that would fail if the guarded behaviour broke, except the empty lease on deletions (F1).
  State shared between steps hides none of them: the destination rows use a branch each, and every merge row starts from a hard reset.
  The rows for checked-out branches and for the real tree sit in flows this diff leaves alone.
- **Deleted against added.** I found no removed assertion that alone guarded W, G, P or U.
  The trailers' reasons agree with the code, but they are not measurements (F2), and the list is incomplete (F7).
- **Lock flow.** The linked worktree takes the lock and the clone's calls wait on it, so one lock serves both.
  Tracking refs are compared before the release and again after it, and a ref moved past the pushed commit stays.
  The blocked check still rests on a 500 ms window, as it did before: a slow machine can miss a missing lock, never fail a correct one.
- **Refusals per method.** The invalid-argument rows cover each folded method but `DeleteRemoteTagsLeased` (F1).
- **Figures.** Production lines (8,900 and 8,900), test lines (6,649 and 4,458) and top-level tests (47 and 19) match the two trees.
  Only the git-call figure is stale (F6).
- **Stale mentions.** Only benchmark and research records still name a deleted test, and both `pull.go` comments are true.

### [MEDIUM] Empty leases on deletions are untested

**Location:** `internal/gitrepo/invalidargs_test.go:73`
**Issue:** D8 lists "stale and empty leases on branch and tag deletion" among the rows that must survive.
The flow holds the stale half for both.
The `DeleteRemoteBranchLeased` row passes only `abc` and `--help`.
`DeleteRemoteTagsLeased` has its own `validSHA` check in `tagdelete.go`, and no test reaches it.
The board entry judges a refusal once per verb, so `TestValidSHA`'s empty row does not stand in.
The base had neither case, so this is a listed row left unbuilt, not a check the diff removed.

### [MEDIUM] Loosened checks carry reasons, not measured causes

**Location:** `internal/gitrepo/localwrites_integration_test.go:26`
**Issue:** The rubric asks a `Loosened-Check:` trailer for a measured cause, and none of these names one.
The answer key asks for the removals, so the finding goes to the run's parent and the code stays.

### [LOW] A failed round subtest leaves the round lock held

**Location:** `internal/gitrepo/push_integration_test.go:393`
**Issue:** `awaitQueuedPushes` ends the subtest with `t.Fatalf` before `held.Release()`.
The loop then starts the next subtest, which takes the same lock with a blocking acquire.
The deleted test gave each row its own clone, so one row could not block another.

### [LOW] A failure under the held remote-refs lock never releases it

**Location:** `internal/gitrepo/remoterefslock_integration_test.go:48`
**Issue:** `requireAllWaiting` and `awaitLanded` can end the test before `releaseAndWait` runs.
The deleted tests released the lock in a `t.Cleanup`.

### [LOW] A push that fails early is reported as a blocked transfer

**Location:** `internal/gitrepo/remoterefslock_integration_test.go:96`
**Issue:** The deleted `pushUnderHeldLock` watched for the call's return while it polled origin, and failed at once with the call's error.
`awaitLanded` only polls origin's files.

### [LOW] The git-call figure is one short

**Location:** `_lym/landing/summary.md:23`
**Issue:** D12 wants the figure from a run of the part as it stands.
The description states an older count and explains the gap in place of measuring again.

### [LOW] The list of removed checks is not complete

**Location:** `_lym/landing/summary.md:79`
**Issue:** The old tests asserted the four items named in the fix.
No trailer and no line of the description names them.
None of them alone guards a listed risk, so the claim is wrong, not the removals.

### [LOW] Doc comments are on the tests and missing from their steps

**Location:** `internal/gitrepo/push_integration_test.go:38`
**Issue:** `scribe:code-quality` gives a test function no docstring and every other function one.
The new files do the reverse in the places the fix lists.

## Rejected

- `gitkit.CommitFileOnBranch` lost its last caller outside its own kit (lens code-affected-set): true, but D11 keeps this part inside `internal/gitrepo` apart from named edits, so removing the helper is not this diff's work.
- The 500 ms window of `requireAllWaiting` as a timing dependence (handler): the window stood at the base, and a correct lock can never fail it.
