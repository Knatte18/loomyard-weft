---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/broadsync_test.go#TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection
    summary: The push test has no row for the gone, teardown_lock or anchor_change classes PushPairAnchored produces, so the Goal's push rejection classes are only partly covered and the change description's one-row-per-class claim is false.
    fix: "In the rows slice of TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection, add three rows, each asserting the class through requireSyncPushFailure, the owed state through fabricengine.IsPushOwed, and the local and origin tips unchanged. (1) teardown_lock: hold fabriclayout.TeardownLockPath(p.hub.Location.HubPath, p.slug) through lock.AcquireWriteLock, as broadmerge_test.go's takeover test does, and push with fabriclayout.PairPush{LockWait: 20 * time.Millisecond} instead of syncPush's unbounded wait; want fabriclayout.PushFailureTeardownLock. (2) gone: delete the pair's records branch on p.hub.RecordsBare with update-ref -d after a local commit; want fabriclayout.PushFailureGone. (3) anchor_change: commit a different lymcwd.AnchorFileName on origin's records branch through gitkit.CommitOnBare; want fabriclayout.PushFailureAnchorChange. Unverified: the exact origin states that make internal/fabriccore/pushside.go return gone (line 430) and anchor_change (line 474) were not read, so check each row fails before the class is produced. The new gitkit calls raise the builder total, so set builderCallCap in builderbudget_test.go to the new total. If a class is left out on purpose, instead change the summary's \"one row per rejection class\" to name the classes the test covers."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-single-repo-hub.md:15
    summary: PATTERN-single-repo-hub.md and PATTERN-run-fsm.md still name thirteen engine tests the diff deletes as the tests that hold their rules.
    fix: "In pattern/PATTERN-run-fsm.md, replace TestPushPairAnchored_PushesBothSidesRetriesAndReportsEachSide (lines 42 and 54) with TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection, replace TestHandOverTips (line 69) with TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver, and drop the TestOriginCodeTip citation at line 81, keeping the shedengine one. In pattern/PATTERN-single-repo-hub.md, drop the TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable half of line 15, keeping TestPrimaryWeftBranch, and drop the sentences at lines 31, 44-47 and 59-62 that name TestOriginNamespaceAt, the TestOneRepository* tests and the TestCloneHub_OneURLRefusals, TestCloneSingleRepo_* and TestCloneOneURL_* tests: no remaining engine test builds a one-repository hub, since newBroadHub builds a two-repository one."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/broadrig_test.go#mustGit
    summary: In a counting run, git the remote-refs lock test runs while Pull is parked carries no fixture marker, so it lands in Pull's trace directory and is counted as Pull's own processes.
    fix: "In broadrig_test.go's mustGit, set cmd.Env = append(os.Environ(), gitkit.FixtureGitEnv+\"=1\") before running, so the clone, checkout and push pushCommitToOrigin makes, and the receive-pack the push starts, carry the marker. In broadlocks_test.go's TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited, move `originTip := refAt(t, h.RecordsBare, \"refs/heads/\"+branch)` below the finish() call, since refAt's gitexec.Run carries no marker and origin's tip does not move after the push. A reference to gitkit.FixtureGitEnv is no call, so builderCallCap stays."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:67
    summary: The change description's To check by hand section says the new broad tests have not been run, but tier1 of this tree passes all of them.
    fix: "In _lym/landing/summary.md's ## To check by hand, replace the item \"The new tests have not been run.\" and its sub-text with a line stating that `lym gate test --tier 1 ./internal/fabricengine` passes on this tree."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadmerge_test.go:285
    summary: The hand-over test computes the expected parent tag name with fabriclayout.OwnerArchiveTagName, the helper the code under test uses, so the name half of that assertion passes by construction.
    fix: "At broadmerge_test.go:285, replace `fabriclayout.OwnerArchiveTagName(slug, merge)` with the literal form `\"archive-owner/\" + slug + \"/\" + merge[:12]`, as the rig's wantArchiveTag spells the run archive tag; keep the check that the tag on origin points at merge."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/broadrig_test.go:68
    summary: traced calls t.Fatalf when it cannot make the trace directory, but the lock tests call traced from parkOnHeldLock's goroutine, where FailNow does not stop the test.
    fix: "In traced, replace the t.Fatalf on the MkdirAll failure with returning the zero R and an error wrapping the MkdirAll error (`var zero R; return zero, fmt.Errorf(\"make the trace directory of %s: %w\", verb, err)`), so the caller's own error check reports it from whichever goroutine made the call."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/commit.go:49
    summary: Production comments still say tests swap or use seams that no remaining test sets, now that the narrow tests and their export_test.go setters are deleted.
    fix: "Correct the comments that claim a test use: commit.go:49 (spawnDetachedPushFn, drop \"; tests swap it for a recorder\"), destroy.go:1307 (the refill field, drop \"tests use it to play a late writer\"), junction.go:417 (drop the sentence that the split exists so the loop can be tested against a synthetic slice) and corrindex.go:4 (drop the sentence about keeping its tests untagged). Change comments only, so the commit stays D1's before side with no engine behaviour change."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubforge/hub.go:441
    summary: hubforge comments justify their design by fabric's live-state matrix and cells, a harness the diff deletes.
    fix: "In internal/hubforge/hub.go:441, replace \"The live-state matrix's pairs\" with \"A broad engine test's pairs\"; in internal/hubforge/seed.go:60, replace \"fabric's live-state cells\" with \"fabric's broad engine tests\"."
---

### [MEDIUM] Push rejection classes only partly covered

**Location:** `internal/fabricengine/broadsync_test.go#TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`

**Issue:** The Goal asks for "push, success and the rejection classes".
The test has rows for not_fast_forward on both sides, other, transport, rewound and deferred.
`fabriclayout/pushtypes.go` also defines gone, teardown_lock and anchor_change.
The lens found producers for these on the `PushPairAnchored` path, at `pushanchored.go:211,411-425` and `fabriccore/pushside.go:430,474`, and none has a row.
The change description says "one row per rejection class", which the test does not bear out.
auth and held_back are left out of this finding: a local hub cannot fake a credential refusal, and held_back comes from a landed-on branch, not from the pair push.

### [MEDIUM] Rule background files cite deleted tests

**Location:** `pattern/PATTERN-single-repo-hub.md:15`

**Issue:** `pattern/PATTERN-single-repo-hub.md` lines 15, 31, 44-47 and 59-62 still name engine tests the diff deletes as the tests that hold their rules.
So do `pattern/PATTERN-run-fsm.md` lines 42, 54, 69 and 81.
No test of those names exists any more.

### [MEDIUM] Counting run attributes unmarked test git to Pull

**Location:** `internal/fabricengine/broadrig_test.go#mustGit`

**Issue:** `traced` sets `GIT_TRACE2_EVENT` process-wide for the whole call.
In `TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited`, the call is parked on the held lock while the test goroutine runs `pushCommitToOrigin` and `refAt`.
`mustGit` uses a bare `exec.Command`, and `refAt` uses `gitexec.Run`, so neither git carries `LYM_FIXTURE_GIT`.
Their trace files land in Pull's directory unmarked, and D1's per-verb count adds them to Pull's figure.
The rig's header says fixture git can be left out, and for these processes that is false.

### [LOW] Change description says the tests were never run

**Location:** `_lym/landing/summary.md:67`

**Issue:** `lym gate test --tier 1 ./internal/fabricengine` passes on this tree.
That run's log lists every broad test, the destruction gate rows and the push rows passing.
The "To check by hand" item that the tests were not run is stale.

### [LOW] Tautological owner tag name

**Location:** `internal/fabricengine/broadmerge_test.go:285`

**Issue:** The expected tag name comes from `fabriclayout.OwnerArchiveTagName`, the helper `HandOverTips` uses to name it.
A wrong format in that helper passes the assertion.

### [LOW] t.Fatalf off the test goroutine

**Location:** `internal/fabricengine/broadrig_test.go:68`

**Issue:** `parkOnHeldLock` runs the verb, and so `traced`, on a goroutine of its own.
A `MkdirAll` failure there calls `t.Fatalf` off the test goroutine, and Go's testing package does not support that.

### [LOW] Production comments name deleted test uses

**Location:** `internal/fabricengine/commit.go:49`

**Issue:** `commit.go:49`, `destroy.go:1307`, `junction.go:417` and `corrindex.go:4` describe tests that swap, use or test their code in ways no remaining test does.
The setters lived in the deleted `export_test.go`.

### [LOW] hubforge comments name the deleted live-state harness

**Location:** `internal/hubforge/hub.go:441`

**Issue:** `hub.go:441` and `seed.go:60` explain hubforge's design through the live-state matrix and its cells.
The diff deletes that harness and drops it from `doc.go` and `docs/overview.md`.

## Rejected

- code-correctness F2 and code-tests finding 1 (forced removal of `sidecar` passes with the ownership check removed): both cite `remove.go:993-996`, but that branch fires only when the target is absent (`!pathPresent(target)`).
  With ownership bypassed, git refuses an unregistered directory that is still present, and `removeWorktreeLeftover` deletes it.
  The row's `requireStands(target, true)` then fails, so the row does catch the removed check.
- add.go:31 in the code-affected-set lens's comment finding: "Tests set these fields directly" is a general statement about AddOptions that stays true. It is dropped from F7.
- Loosened checks over the deleted test files: D7 orders the deletion of every other engine test, so the removal is the answer key's and not a loosened check.
  `broadflows_test.go` and `broadlocks_test.go` only wrap verb calls in `traced` and swap the deleted fixture for the rig.
  `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` keeps the same conflict, branch commit and assertions.
  `cmd/lym/cwdmutation_test.go` drops only the entry for a deleted file.
  No commit carries a `Loosened-Check:` trailer, and none is needed.
- Lost coverage of the one-repository hub layout and of the clone seed rollback: the deleted tests held these, and no broad test builds a one-repository hub.
  D7 requires that deletion, so a finding would be against the answer key. It is recorded here for the parent to weigh, and F2 handles only the stale citations.

## Focus answers

- D7 flow shapes: every item has a broad test that drives the exported API and asserts refs, files, errors and mutation kinds.
  The one gap is the push classes in F1.
- Destruction gate: the table covers containment, ownership and dirtiness through `RefusalOf`, and force through the forced and unforced `Remove` rows.
  This matches `checkPathRequest`'s four steps in `destroy.go`.
  The required-seam test is not parallel and refuses before acting, as D7 asks.
- Trace2 switch: `FABRICENGINE_TRACE2_ROOT` sets a per-call directory and is off when unset.
  It records `LYM_FIXTURE_GIT` and is documented in the rig header. F3 is the exception.
- Cap and count: `builderCallCap` is 63, which matches a count of the remaining files' hubforge and gitkit calls.
  63 is within 400.
  The engine has 18 top-level tests plus `TestMain`, within 60, and only the two cap tests sit beside the broad tests.
- Docs: `doc.go` documents only its own package.
  `docs/overview.md` and the sandbox doc follow from the cut and name no tooling.
- Hygiene: every test opens with `tiergate.Require`, and the hooksPath and seam tests are not parallel.
  The lock tests order themselves through the lock-wait hook, not timing.
