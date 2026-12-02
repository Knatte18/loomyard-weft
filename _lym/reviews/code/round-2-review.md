---
verdict: BLOCKING
findings:
  - id: F9
    carries: F1
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/broadsync_test.go#TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection
    summary: The push test has no row for the auth class PushPairAnchored produces (executor.go:213 maps gitrepo.ErrPushAuthRefused to OutcomeAuthRefused, which fabriccore/pushside.go:475 classes as PushFailureAuth), so the Goal's push rejection classes are still only partly covered, and the change description's one-row-per-class claim at _lym/landing/summary.md:27 still names fewer classes than PushPairAnchored produces.
    fix: "In the rows slice of TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection in internal/fabricengine/broadsync_test.go, add a row named AuthRefusalOnOriginIsClassAuthAndKeepsTheLocalCommit, built like the OriginDecliningThePushIsClassOtherAndKeepsTheLocalCommit row: capture codeBefore, write p.hub.CodeBare's hooks/pre-receive as an executable script that prints \"remote: Permission to acme/code.git denied to someone.\" to stderr and exits 1 (gitrepo's push_test.go:319 uses the same wording to trigger authRefusalTriggers in gitrepo/push.go:57), commit a code file and a records file, push through syncPush, then call requireSyncPushFailure(t, p, err, fabriclayout.RepoCode, fabriclayout.PushFailureAuth) and require origin's code branch at codeBefore, origin's records branch at the records tip and the local code HEAD at the code tip. Add the auth class to the test's doc comment list of rows and to the parenthesised class list at _lym/landing/summary.md:27. Unverified: that the code side of PushPairAnchored reaches gitrepo's mapPlainPushError (the declined-push row's PushFailureOther outcome shows hook stderr reaches the classifier, but the call chain from pushclassified.go to push.go was not read), and whether fabricengine.IsPushOwed reports an auth failure as owed, so assert no owed state unless the row shows it. The row makes no hubforge or gitkit call, so builderCallCap stays."
  - id: F10
    carries: F7
    severity: LOW
    class: consistency
    location: internal/fabricengine/commit.go:49
    summary: "The four sites F7 named are corrected, but production comments elsewhere in the engine still claim a test sets or uses a seam that no remaining test sets, now that the narrow tests and their export_test.go setters are deleted: add.go:25 names `SetAddBeforeWeftReplaceHookForTest`, which no longer exists, scratchlink.go:31 and :35, anchormove.go:21, revert.go:23 and remove.go:566-567."
    fix: "Correct each comment so it claims no test use: in internal/fabricengine/add.go:25 replace \"It is nil in production; only a non-parallel test sets it, through `SetAddBeforeWeftReplaceHookForTest`.\" with \"It is nil in production.\"; in internal/fabricengine/scratchlink.go:31 drop \"It exists so a test can recreate `.scratch` in that window; production never sets it.\" in favour of \"Production never sets it.\", and at :35 replace \"It is a variable so a test can make the answer fail; production uses the real check.\" with \"Production uses the real check.\"; in internal/fabricengine/anchormove.go:21 replace \"stands in for the failures of a weft move that a test cannot provoke; its zero value is production\" with \"stands in for failures of a weft move; its zero value is production\"; in internal/fabricengine/revert.go:23 drop the sentence \"It takes no git and no I/O, so a test can run it against a hand-built index.\"; in internal/fabricengine/remove.go:566-567 end the comment at \"runs with the slug just before a Remove's store housekeeping.\" and drop \"so a test observes whether the housekeeping ran.\" Comments only, so the commit stays D1's before side. No test in internal/ sets addBeforeWeftReplaceHook, scratchBeforeLinkHook, scratchPathTracked, anchorSeams, classifyCorrespondence or housekeepHook (grep over *_test.go found none)."
  - id: F11
    severity: BLOCKING
    class: design
    location: internal/fabricengine/broadsync_test.go#emptyRunLedger
    summary: "The fix for F1 adds emptyRunLedger, a hand-written RunLedger registered through fabricengine.RegisterBoltReplayer, which stands in for the board's run ledger (boardengine.FabricReplay fills that seam in production). PATTERN-test-stand-ins forbids this: a fake of an interface the module declares still simulates the module that fills it, and no change adds such a stand-in. The gone class it enables is already held with the real replayer by TestPush_BoardReplay in internal/boardengine/pushreplay_integration_test.go:233."
    fix: "In internal/fabricengine/broadsync_test.go delete the emptyRunLedger type and its six methods, the installEmptyRunLedgerOnce variable, installEmptyRunLedger and the RecordsBranchGoneFromOriginIsGoneAndKeepsTheLocalCommits row, and drop the now unused \"sync\" import. In the test's doc comment replace \"The last two are a records branch gone from origin and a records branch origin gave another anchor.\" with \"The last is a records branch origin gave another anchor.\" In _lym/landing/summary.md:27 drop \"gone\" from the class list and add a sentence that the gone class, which reads the board's run ledger, is held by `TestPush_BoardReplay` in `internal/boardengine`, where the board's real replayer is registered. The row made no hubforge or gitkit call, so builderCallCap stays at 64. PATTERN-test-stand-ins wins over D7's call for every rejection class in the engine's push test, since the engine's tests may not import the board (PATTERN-fabric-core) and may not fake it."
prior:
  - id: F1
    status: open
    answer: The teardown_lock, gone and anchor_change rows are added, but PushPairAnchored also produces the auth class, which still has no row; carried as F9. The gone row's run-ledger fake is a new defect, raised as F11.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: commit.go, destroy.go, junction.go and corrindex.go no longer claim a test use, but the same claim stands in add.go, scratchlink.go, anchormove.go, revert.go and remove.go; carried as F10.
  - id: F8
    status: resolved
---

### [MEDIUM] The push test still has no auth row

**Location:** `internal/fabricengine/broadsync_test.go#TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`

**Issue:** The class enum in `internal/fabriclayout/pushtypes.go` has ten classes.
`PushPairAnchored` reaches `PushFailureAuth` through `executor.go:213` (`gitrepo.ErrPushAuthRefused` → `OutcomeAuthRefused`) and `fabriccore/pushside.go:475`.
The rows now cover not_fast_forward on both sides, other, transport, rewound, deferred, teardown_lock, gone and anchor_change, but not auth.
The deleted `executor_test.go` held the engine's auth mapping with an `AuthRefused` row, and no remaining engine test covers it.
`held_back` is produced by the prime's landing push, not by `PushPairAnchored`, so it needs no row here.
The change description's "one row per rejection class" therefore still names fewer classes than the verb produces.

### [LOW] Production comments still claim test uses that no test makes

**Location:** `internal/fabricengine/commit.go:49`

**Issue:** The fixer corrected the four sites F7 listed, and those four files are now clean.
The defect F7 named still stands in other engine files the diff left untouched.
`add.go:25` names `SetAddBeforeWeftReplaceHookForTest`, a setter that existed only in the deleted test support.
`scratchlink.go:31` and `:35`, `anchormove.go:21`, `revert.go:23` and `remove.go:566-567` justify a seam by a test that sets it, and no test in the repository sets any of them now.
Commit `ae37884cf` describes itself as dropping "the remaining comments that name a test use no test makes", but these were left.

### [BLOCKING] The gone row fakes the board's run ledger

**Location:** `internal/fabricengine/broadsync_test.go#emptyRunLedger`

**Issue:** `emptyRunLedger` implements `fabricengine.RunLedger` by hand: `Runs` returns no runs for any content.
It is registered process-wide so the gone judgment in `pushclassified.go:907` reads it.
In production that seam is filled by `boardengine.FabricReplay`, registered at `cmd/lym/main.go:179`, so the fake simulates the board module.
PATTERN-test-stand-ins: "An interface the module under test declares does not make its fake the module's own: when another module fills the seam in production, the fake simulates that module", and "No change adds a stand-in this rule forbids."
Its way forward, "When it cannot [drive the real module], the test belongs in that module", is already met.
`TestPush_BoardReplay`'s subtest `AnEntryNotEndedWritesAGoneRecordAfterTheBackoff` in `internal/boardengine` drives `PushPairAnchored` to a `PushFailureGone` record with the board's real replayer.
D7 asks the engine's push test to cover the rejection classes, but the constraint wins for this class: the engine's tests can neither import the board nor fake it.

## Focus answers

- **Fixture marker during a parked verb.**
  Not a defect.
  While a verb is parked, the lock tests' test goroutine runs `commitFile`, `pushCommitToOrigin` and nothing else.
  `commitFile` goes through `gitkit.CommitFile`, which uses `gitkit.Git`, and `gitExit` sets `fixtureGitEnviron()`.
  `pushCommitToOrigin` uses `mustGit`, which now appends `gitkit.FixtureGitEnv=1`, plus `gitkit.CommitFile`.
  `refAt`, whose `gitexec.Run` carries no marker, now runs only after `finish()`.
- **Push rejection classes.**
  Not every class is covered: auth is missing (F9).
  The gone row's coverage rests on a forbidden stand-in (F11).
- **Pattern citations.**
  Not a defect.
  Every test name cited in `pattern/PATTERN-run-fsm.md` and `pattern/PATTERN-single-repo-hub.md` exists at HEAD.
  No pattern file cites a test deleted from `internal/fabricengine`.
- **Seam comments in commit.go, destroy.go, junction.go and corrindex.go.**
  Not a defect in those four files.
  Their remaining mentions of "test" describe a check, not a test use.
  The same defect stands in other engine files (F10).

## Rejected

- `builderCallCap` is 64, and a count of the `hubforge.` and `gitkit.` calls in the engine's test files, `HermeticGitEnv` excluded, gives 64.
  The summary's figure matches; only commit `3ea3b07e1`'s message says 63, from before the F1 fix.
- The engine has 19 `func Test` declarations, `TestMain` included, against 466 at the base, within D1's 60.
- The `ForcedRemove...` gate row matches a substring that the gate refusal and git's own refusal both print.
  With the target required to stand, the git branches that pass the match cannot leave a clean pass, so the row is no false positive.
