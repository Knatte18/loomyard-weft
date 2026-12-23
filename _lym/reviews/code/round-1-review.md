---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/fabriccli/anchor_integration_test.go:71
    summary: "The deleted child-fork step alone checked that moving a pair's anchor leaves a child's anchor record as it was, and no kept test does"
    fix: "In the subtest `The verb prints the anchor and moves a pair to sub` of `TestCommand_Anchor`, call `hubforge.AddPairWith(t, h, \"child\", fabricengine.AddOptions{Parent: slug})` before the `--set sub` run. After the run, assert that `gitkit.Git(t, h.PairRecordsSibling(\"child\"), \"show\", \"HEAD:\"+lymcwd.AnchorFileName)` is `.`, and that `lymcwd.NamedWorktree(h.Path, \"child\")` returns `AnchorRel` `.` with no error. Every name is already imported by the file. The deleted step's `commit` and `merge` runs need not come back. Unverified: that the assertion fails when a move also rewrites a child's marker."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/fabriccli/addpushsync_integration_test.go:167
    summary: "The unset-seam refusals of the push, takeover and origin-read functions were deleted, and the test named as their cover drives other verbs"
    fix: "Add one step to `TestCommand_PushAndSyncFlow` after `PushWaitsOutAHeldTeardownLockThenPushesBothSides`. The test is serial, so it may unset process-wide seams. Resolve the pair with `lymcwd.NamedWorktree(h.Path, beam)`, commit one unpushed file on `h.PairRecordsSibling(beam)`, and loop over rows that unset one seam, make one call and restore the seam with the function the setter returns. With `fabricengine.SetRunRecordPaths(nil)` call `PushPairAnchored`, `CoalescePushRequest`, `TakeOverRun`, `ReadUpstreamTakeover`, `OriginRunStatus` and `OriginCodeTip`. With `fabricengine.SetStatusCodec(nil)` call `ReadUpstreamTakeover`, `OriginCodeTip`, and `PushPairAnchored` and `CoalescePushRequest` with `fabriclayout.MachineNames{Current: \"neve\"}`. With `fabricengine.SetRunLocks(nil)` call `TakeOverRun`. Each row wants an error holding the seam's name (`fabriccore.SeamRunRecordPaths`, `SeamStatusCodec`, `SeamRunLocks`, from `internal/fabriccore`, which the file must import) and origin's records tip unchanged. The call shapes are in the `refusals` table of the deleted `requiredseams_integration_test.go` in the review base. Unverified: that each row fails once its verb stops asking."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabriccli/addpushsync_integration_test.go:167
    summary: "No test holds that an origin reconcile leaves the prime's records alone while the prime's run lock is held, since the only one was deleted with the seams test"
    fix: "Add one step to `TestCommand_PushAndSyncFlow` before the unreachable-origin steps, taken from the deleted `requiredseams_integration_test.go` in the review base. Commit a file on `h.PrimeRecords()`, push its branch, and run `git reset --keep HEAD~1` there. Make the directory of `shedrun.PrimeRunLock(h.Location)` and hold that path with `lock.AcquireWriteLock`; the file already imports both packages. Run `fabricengine.ReconcileOrigin(h.Location, fabriclayout.ReconcileScope{}, fabricengine.OriginSeams{}, fabricengine.ReconcileOptions{})` and release the lock. Assert that the outcome with `Prime` set and `Repo` `fabriclayout.RepoRecords` has state `fabriclayout.BranchBusy` and `BusyLock` `prime`, and that the records HEAD is unchanged. End the step with `git merge --ff-only @{upstream}` in the prime's records, so later steps start level with origin. Unverified: that `@{upstream}` is set there at that point, and that the step fails when the installed lock path is wrong."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabriccli/addpushsync_integration_test.go:288
    summary: "The deleted clean-hub test alone checked that `shortname` commits its record by itself and leaves a pending board write uncommitted, and nothing holds that now"
    fix: "Extend the step `ShortnameKeepsTheRecordedName` after its refusal. Remove `fabriclayout.ShortnameFileName` from `h.BoardDir()` and commit the removal with `fabricengine.NewBolt(h.BoardDir()).Commit(\"test: remove the shortname record\", fabricengine.SyncOptions{})`. Write an untracked `pending-board-write.md` there and run `shortname` with `hubforge.TestShortname`, wanting exit 0. Assert that `git show --name-only --format= HEAD` in the board lists `fabriclayout.ShortnameFileName` alone and that `git status --porcelain -- pending-board-write.md` is not empty. Then remove the pending file, since the later `hubforge.SeedFabricConfig` commit would sweep it in. Rename the step to cover both outcomes. Unverified: that it fails once `CommitShortname` commits through `Bolt.Commit`."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/fabriccli/hubpull_integration_test.go:84
    summary: "When the lock-wait step fails before its release, the parent lock stays held and the next step's pull can block until the test binary times out"
    fix: "In `RunsOnceTheHolderReleases`, wrap the `store.Release(branch, holder)` call in `release := sync.OnceFunc(...)` that reports a failure with `t.Errorf`. Once the pull goroutine is started, register `t.Cleanup(func() { release(); <-done })`, and call `release()` where the test releases the lock now. Wrap the subtest as `if !t.Run(...) { return }`, so `DirtyPrimeStopsAndFailsTheVerb` does not run after a failed first step. Add the `sync` import."
  - id: F6
    severity: LOW
    class: scope
    origin: "lens:code-scope"
    location: internal/fabriccli/anchorqueue_integration_test.go:51
    summary: "The dropped pruned-tracking-ref row alone reached the branch that keeps an already pushed landing out of the push ledger"
    fix: "Restore the row `{name: \"ParentWithItsTrackingRefPruned\", prunedRef: true}` with its `prunedRef` field and its set-up, which deletes `refs/remotes/origin/<branch>` with `git update-ref -d` and restores it in `t.Cleanup`. The base version of the file holds the exact lines. Leave the row `CommitsTheRepositoryLacks` out."
  - id: F7
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/fabriccli/addpushsync_integration_test.go:43
    summary: "The bypass push step says both upstreams advance, but the code side has nothing unpushed, so a push that ignored `--warp-path` would pass"
    fix: "In `BypassPushAdvancesBothUpstreamsAndPointsTheTraceSinkAtItsHub`, commit a file on `prime` with `gitkit.CommitFile` beside the records commit, before `wantWarpSHA` is read, and say in the comment that both sides hold an unpushed commit. `coalescePushSides` hands the given code path to `pushSideDetached` with no check for the prime. Unverified: that `pushSideDetached`, which was not read, has none either. If it does, drive the step over the pair `beam` after `AddParentForksFromThePair` instead."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: "The change description claims cover that the named tests do not give, and leaves out deleted checks of records"
    fix: "Correct these rows once the test changes of this review are in. In the `TestCommand_CleanHubScenario` row, name the shortname record committed by itself, which moved into the flow, and the pollution report of `pairs`, which nothing here holds. In the `TestCommand_AdoptRemoteWeftScenario` row, say that `broadreconcile_test.go` recreates a records worktree from a local branch, and that the rules in `internal/fabriccore` alone hold a reconcile that adopts origin's records branch. In the `TestInstallRequiredSeams` row, say that `TestRequiredSeams_RefuseAVerbBeforeItActs` holds the unset seams for the run-record read, the transition return, pull and add, and that the flow holds them for push, takeover and the origin reads, with the reconcile that meets the prime's held run lock. In the `TestCommand_Anchor` row, drop `nothing holds the child's kept anchor`. In the row of `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`, drop the pruned tracking ref. Then restate the After figures for test lines and git calls from the branch's own tree."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/fabriccli/addpushsync_integration_test.go:120
    summary: "The step name says the push waits out a held teardown lock, while the step checks that the push skips and returns"
    fix: "Rename the step `PushWaitsOutAHeldTeardownLockThenPushesBothSides` to `PushSkipsUnderAHeldTeardownLockThenPushesBothSides`. No other file names it."
  - id: F10
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: internal/fabriccli/addpushsync_integration_test.go:236
    summary: "The unreachable-origin steps check that the error names origin, which the test's own path `missing-origin` already satisfies"
    fix: "In the `unreachable` helper, point the URL at `filepath.Join(h.Container, \"missing-remote\")`. The probe's own error names origin without the URL, in `remoteHeadTip` of `internal/fabricengine/remoteleftover.go`."
---

The cut does what the record asks.
The broad tests D5 names are in place, the scenarios on its Goes list are gone, and no production symbol is added.
Production lines stay at 5154, test lines fall from 5701 to 3152 and top-level tests from 23 to 18, all counted from both trees.
A fresh tier1 run of `internal/fabriccli` at HEAD passed: 100 passed, 0 failed, 0 skipped.

Four deleted checks guarded a wrong record, a missing refusal or a run in use, and nothing kept holds them.
The two additions to D2 ask for such a check to move into a kept flow, so each fix extends an existing one.
A missing test is never blocking under the rubric, so the verdict is APPROVED.
No fault was put into the production code in this review: each gap comes from reading the tests and searching for other cover.

### [MEDIUM] A child's anchor record across its parent's move is unguarded
**Location:** `internal/fabriccli/anchor_integration_test.go:71`
**Issue:** The deleted subtest checked that a child forked before the move keeps its committed marker and its anchor.
The kept subtests move a pair with no child, and move the prime.
A search for `--set` anchor moves and `BeginAnchorChange` in tests found no other test with a child.
The change description says so itself: "nothing holds the child's kept anchor".
A wrong marker is a record written wrong, the fifth risk, so the assertion has to move into a kept flow.

### [MEDIUM] Unset-seam refusals lost their verbs
**Location:** `internal/fabriccli/addpushsync_integration_test.go:167`
**Issue:** `TestRequiredSeams_RefuseAVerbBeforeItActs` drives `UpstreamRunUnfinished`, `ReturnToPreviousTransition`, `Pull` and `Add`.
The deleted test drove `PushPairAnchored`, `CoalescePushRequest`, `TakeOverRun`, `ReadUpstreamTakeover`, `OriginRunStatus` and `OriginCodeTip`.
The only other test that unsets a seam is `internal/shedengine/replayfinalize_integration_test.go:166`, whose subject is the replay.
The rows in `internal/fabriccore` test the rule, and the board entry says such a table does not show that a verb asks it.
Each of these functions asks for its seams itself, so each can lose the check alone.

### [MEDIUM] The origin reconcile's stop at the prime's run lock is unguarded
**Location:** `internal/fabriccli/addpushsync_integration_test.go:167`
**Issue:** `internal/fabricengine/originreconcilemoves.go:38` takes the prime run lock's path from the installed run locks.
The deleted seams test held that lock and checked that `ReconcileOrigin` reported the prime's records as busy and moved nothing.
The remaining tests that name `BranchBusy` or `BusyLock` are pure rows or use hand-built reports, and no test outside the path tests uses `PrimeRunLock`.
A wrong path here would let a reconcile move the prime's records under a live run.
Neither the change description nor the commit message names this loss.

### [MEDIUM] The shortname record's own commit is unguarded
**Location:** `internal/fabriccli/addpushsync_integration_test.go:288`
**Issue:** `CommitShortname` exists so that a pending board change is not swept into the commit, as its file header says.
Its one caller is the `shortname` verb.
The deleted step `ShortnameVerb_CommitsTheRecordAlone` was the only test of that, and no kept test records a shortname through the verb.
A break would commit and push a half-written board file.

### [LOW] A failed lock-wait step leaves the parent lock held
**Location:** `internal/fabriccli/hubpull_integration_test.go:84`
**Issue:** `waitForTicket` ends the subtest with `Fatalf` before the lock is released.
The holder is the test process, so the lock still counts as held, and the pull goroutine keeps waiting.
The next subtest runs regardless and queues on the same lock with no way to cancel.
The old test released the lock in a `defer`.

### [LOW] The pruned tracking ref row reached its own branch
**Location:** `internal/fabriccli/anchorqueue_integration_test.go:51`
**Issue:** `queueBackstop` reads `gitrepo.ErrRefNotFound` as an upstream that lacks nothing.
The kept row `CommitsTheParentDoesNotHold` has the same outcome through `ParentHolds`, so it never runs that branch.
If the branch answered the other way, the ledger would record landings nobody owes.

### [LOW] The bypass push proves only the records side
**Location:** `internal/fabriccli/addpushsync_integration_test.go:43`
**Issue:** The step commits on the records side alone, and the prime's code HEAD already equals origin's in a fresh copy.
The code assertion holds without a push, though the step's name and comment say both upstreams advance.
The weakness came over from the deleted file.

### [LOW] The change description overstates its cover
**Location:** `_lym/landing/summary.md:46`
**Issue:** The clean-hub row says the rest "checked output fields, flag refusals and a config commit", which leaves out the shortname record.
The adoption row points to a reconcile that recreates a records worktree from a local branch, while the deleted steps adopted one from origin.
The seams row says the engine test "holds the unset seams", which is true for four verbs only.

### [NIT] A step name says the opposite of what the push does
**Location:** `internal/fabriccli/addpushsync_integration_test.go:120`
**Issue:** The push returns at once with `push_skipped`; it waits for nothing.

### [NIT] The origin text check cannot fail
**Location:** `internal/fabriccli/addpushsync_integration_test.go:236`
**Issue:** Any git error that prints the remote URL contains `missing-origin`.
The exit code and the branch checks still catch a lost guard.

## Focus entries

- **Deleted tests against D2:** four gaps, F1 to F4, and one row, F6.
  The other deletions checked output, loud failures or behaviour the engine flows hold.
- **Kept list against D5:** every test, row and step D5 names as kept is present with its assertions.
  The one addition to a kept narrow test, the dirty prime in `TestCommand_PullHub`, is named in the change description.
- **Steps beyond D5:** the push steps guard a push to the wrong place.
  The four refusals follow the rule that a refusal is judged per verb.
  That rule wins over D5's sentence that the `merge-stage` refusal goes unreplaced, and the description gives the reason.
- **Shared hub:** the origin URL and the added worktree are restored by cleanups of their own steps.
  The reconcile step fails if `resolveWeftBranch` stops refusing.
  The checkout step has two guards behind it, its own probe and then `resolveWeftBranch`, so it fails only when both are lost.
  The verb then still refuses and rolls back, so this is no finding.
- **Seams test:** the unfinished-run assertion is a real guard, over a status the shed module's own type writes.
  No production function is left with only a test as its caller. The lost lock and refusal checks are F2 and F3.
- **Figures and records:** the After git calls, 1273, match the report's cost row, whose `measured` time equals the start of a listed run to the second.
  The Before figure, 2737, is no longer in the report, which keeps the newest run only; the package's tier2 baseline of 2735 is close to it.
  The research outcomes match what the diff removed.
- **Stale mentions:** none outside the bodies of dated study reports.

## Rejected

- `traceSinkMu`'s comment names a write side no test takes (lens code-affected-set): the base has the same comment and no writer either, and the diff changes neither.
- The dropped rows of `TestCommand_HubWithoutItsBoltNamesTheResetClone`: they checked refusal wording, and the kept reset still refuses over work origin lacks.
- The dropped `cleanup --remote` step without `--apply`: `broadflows_test.go` holds the dry run, and `cleanup_test.go` in `internal/fabriccore` the rule.
- The words "tier0" and "tier1" in the change description: the repository owns those names, and D12 asks for the git calls of tier1.
