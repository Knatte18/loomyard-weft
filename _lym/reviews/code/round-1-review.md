---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: docs/research/test-cut-fault-study.md:7
    summary: "The change acts on the fault study by applying its two additions to D2, but the study's preamble and its index entry still say that nothing has acted on it, which PATTERN-research-preamble forbids."
    fix: "In docs/research/test-cut-fault-study.md set the preamble's `status` to `acted-on` and its `outcome` to: the test cut of `internal/pairteardown` judged its tests by the keep rule with both additions, a fifth risk and refusals judged once per verb (`cut-teardown-tests`). In docs/research/README.md, in the entry of test-cut-fault-study, replace the outcome `open; nothing has yet acted on the study.` with the same text. An acted-on outcome must not open with open, declined or superseded. Leave the rest of the report as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/teardown_integration_test.go:319
    summary: "The held driver lock's step passes also when probeQuiet no longer reads that lock, since the later driver-lock check returns the same sentinel; no kept test then guards the reading that keeps a working Go driver from being ended."
    fix: "In the step EachHeldLockRefusesAParkedPair, give requireBusy a third argument, the text the error must contain, and check it with strings.Contains beside errors.Is. For the RefuseWhenBusy request pass `the run lock is held` for the run lock, `the loop is live` for the loop lock and `the Go driver is live` for the driver lock, the blockers busyError in internal/pairteardown/teardown.go words. For the EntryEnded request pass the run lock's path, which runLockRefusal in skip.go names. Unverified: that the step fails once the DriverLock read in probeQuiet is broken; this was traced by reading only."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/pairteardown/runread_test.go:133
    summary: "TestReadRun lost its row for a batten run at Worktree-Teardown, one of the past-the-parent-merge rows D4 keeps, so dropping that row name from ReadRun's landing test would read such a run as not past its merge with no test of the package failing."
    fix: "Add a row to TestReadRun after ALandingWhosePairIsGoneIsPastTheMerge: name `ATeardownWhosePairIsGoneIsPastTheMerge`, fakes `runFakes{battenRow: worktreeTeardownRow}`, wantState `runfsm.Landing`, wantIn `runfsm.Inputs{PastParentMerge: true}`. worktreeTeardownRow is a constant of the same package, in followup.go. In _lym/landing/summary.md set the test-line figure to the new count."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/pairteardown/originseams_test.go:112
    summary: "The origin seam's Teardown lost its only test that a held teardown or records write lock comes back as busy on a lock, and neither the description nor a trailer names a kept test of it."
    fix: "Add a row to the table in TestTeardown_OriginSeams: name `A lock held at the removal is busy on the lock`, removeErr `fabricengine.ErrPairBusy`, wantBusy `fabriclayout.TeardownReport{Busy: true, BusyOn: fabriclayout.BusyOnLock}`, wantSteps `[]string{\"remove\"}`, and no wantErr, since the seam returns the report with a nil error. Import internal/fabricengine if the file does not. In _lym/landing/summary.md set the test-line figure to the new count."
  - id: F5
    severity: LOW
    class: scope
    origin: handler
    location: internal/pairteardown/teardown_test.go:148
    summary: "The fake lost killCaptureErr, and with it the only tests that a failed end of the drift capture job stops Run and EndForCancel before the session ends; the description and the trailers do not name this lost stop."
    fix: "Give fakeSubstrates the field killCaptureErr in its group of errors and return it from killCapture. Add a row `AFailedCaptureEndNeverEndsTheSession` to TestTeardown_CallSequence with quiets quiet, the scripted error, wantErr errScripted and wantCalls `reads + \"quiet,refusal,endOwned,driverLock\"`, and a row of the same name to TestEndForCancel with wantCalls `ended`. Name both rows in the change description's list of narrow rows kept, with the risk that a pair in use is removed, and set its test-line figure to the new count."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/pairteardown/archive.go:195
    summary: "The deleted tests leave injection points in production code that only they varied: logArchive.now and removeAll, the api parameter of closeOpenPullRequest, and the restore result of InstallRunMailDropper."
    fix: "In internal/pairteardown/archive.go drop the fields now and removeAll with their comment, call time.Now and os.RemoveAll where a.now and a.removeAll stand, and correct the comment of `remove`. In pullrequest.go drop the openClient closure and the api parameter, and call pullrequest.Open(originURL) in closeOpenPullRequest. In runmail.go make InstallRunMailDropper return nothing, store with installedRunMailDropper.Store(&d), and cut the second sentence of its comment; its one caller, internal/orchcli/runmail.go, already discards the result. State the removals under Production code in _lym/landing/summary.md and update its production-line figure."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:18
    summary: "The tier1 git-call figure after the change was taken before the last commit, while the answerer's entry asks for it on the committed tree."
    fix: "After this round's other fixes are committed, run `lym gate test ./internal/pairteardown --no-carry --tier 1` and then the same with `--tier 2`, unfiltered. Read each package_costs row with `lym gate report --slug cut-teardown-tests`, and use it only when its `measured` time is, to the second, the `start` of that run in tier_runs. Put both git-call figures in the table and delete the sentence that says the tier1 figure was measured before the last commit."
---

The flows assert every addition D4 lists, and the removal behaves as before without its interface.
The verdict is BLOCKING for F1 alone: the rubric makes every breach of a listed constraint blocking, however small.
I ran the three changed `tier2` flows on this tree through `lym gate test --tier 2`, and all three passed.
I broke no guarded line to see a test fail, since a reviewer edits no target file, so the claims about what a test would miss come from reading.

### [BLOCKING] The fault study still reads as acted on by nothing

**Location:** `docs/research/test-cut-fault-study.md:7`, `docs/research/README.md:634`
**Issue:** The study's verdict asks for two additions to D2.
The board entry adopts them under "Changes to D2", and this change judges its deletions by them.
`PATTERN-research-preamble` says a change that acts on a study "updates the report's preamble and its index entry in the same change".
Both still read "open; nothing has yet acted on the study."
The guard cannot see this: the pattern leaves it to review.

### [MEDIUM] The held driver lock's step does not hold the driver-lock reading

**Location:** `internal/pairteardown/teardown_integration_test.go:319`
**Issue:** Suppose `probeQuiet` read the driver lock as always free.
The wait would pass, `endOwned` would run, and `endOwnedBeforeSession` would find the lock still held and return `driverLockBusyError`.
That error wraps `ErrDriverBusy` too, and the step checks nothing else of the error.
In production `endOwned` ends the registered driver first, so its lock is then free and the removal goes on over a working pair.
The deleted `TestProbeQuietSeesTheGoDriverLock` held this reading.
The description and the commit's trailer both name this step as its cover.

### [MEDIUM] No test reads a run at Worktree-Teardown as past its merge

**Location:** `internal/pairteardown/runread_test.go:133`
**Issue:** `ReadRun` treats the rows `Land` and `Worktree-Teardown` as landing.
The kept rows drive only `Land`.
`TestReadRun_RowNamesMatchTheBattenRecipe` holds the names of the started rows, not which of them count as landing.
D4 keeps the past-the-parent-merge rows for the risks of a skipped gate and a pair in use, and the old row `BattenAtWorktreeTeardownIsPastTheParentMergeWithNoChild` was one of them.

### [LOW] A held lock's busy report from the origin seam is untested

**Location:** `internal/pairteardown/originseams_test.go:112`
**Issue:** `teardownEnded` turns `fabricengine.ErrPairBusy` into a report that is busy on a lock (`internal/pairteardown/originseams.go:203`).
The one test left that names `BusyOnLock`, in `internal/fabriccore/originended_test.go`, feeds the report in by hand.
The answerer's entry asks for a kept test of each refusal through the same verb.
A break would report an error where a busy pair stands, and the pair would stay, so the severity is LOW.

### [LOW] A failed end of the drift capture no longer has a test

**Location:** `internal/pairteardown/teardown_test.go:148`
**Issue:** `EndSession` and `EndForCancel` both stop when `killCapture` fails, so no worktree is removed under a live capture.
The rows `CaptureKillFailureStopsBeforeTheLoopSeizeAndTheSessionEnd` and `CaptureJobTerminationFailureRefusesNamingTheCancelBeforeAnyStrandIsStopped` held that.
The change keeps the sibling stop for an unreadable process registry, for the same risk.
The trailer says each dropped outcome is held elsewhere or guards no risk, which is not so here.
Only Windows has such a job, so the severity is LOW.

### [LOW] Injection points without a user stay in production

**Location:** `internal/pairteardown/archive.go:195`, `internal/pairteardown/pullrequest.go:87`, `internal/pairteardown/runmail.go:20`
**Issue:** Each took another value only in a test this change deletes.
D9 keeps the other injected fields "since kept tests use them", and no kept test uses these.

### [LOW] The tier1 figure is not from the committed tree

**Location:** `_lym/landing/summary.md:18`
**Issue:** The figure 1875 comes from the run started 17:00:52, and the last commit is from 17:01:53.
The description says so itself.
A later `tier1` run of the package, measured 17:03:05, shows 1876 git calls.
Both are below the 1906 stated for before, so D12's bound holds.

## Answers to the focus directive

- **Deleted rows:** F2, F3, F4 and F5 are the gaps found; the other dropped rows I weighed vary wording, order or an outcome a kept row or flow holds.
- **Refusals once per verb:** F4 and F5.
  The owed landing is driven through `Run`, `RemovePair` and `EndForCancel`.
- **Trailers:** true but for `TestProbeQuietSeesTheGoDriverLock` (F2) and one dropped stop of `TestTeardown_CallSequence` (F5).
  `TestSettleClaim` reaches every settlement.
- **Flows:** every D4 addition is asserted; F2 is the one assertion that would not fail.
- **`7251e5dc3`:** the cause is as stated.
  A held records commit is the ceiling of what a removal sends to origin, and the stop report was committed after it.
  `internal/fabriccore/removal_test.go` holds the ceiling, and `internal/fabriccli/removelanding_integration_test.go` holds that no ref on origin reaches the held commit.
  That is the designed behaviour, so it is no finding.
- **`removal.go`:** the three cases are unchanged and no function lost its last caller; F6 lists the injection points that did.
- **Kept rows and figures:** the kept rows beyond D4's list are named with a risk; F7 is the one flaw in the figures.
- **Stale names:** none found in code, patterns or guard lists.
  The three docs edits are right, and F1 is the study they leave out.

## Rejected

- The three `tier2` tests under "Changed tests left unrun" are not named as unrun in the description: the notice covers only the latest verify call. The writer's whole-package `tier2` run started at 17:01:57, after the last commit, and they passed again in my run, so calling them unrun would be false.
- Rows for a survivor or a held driver lock that go on without `RefuseWhenBusy`: they hold a caller's chosen policy and its report, not a refusal.
- The failed board read after a removal: `settleBoardClaim` returns on that error, and its zero answers would write nothing either.
- `TestSessionsOfOtherPairs`: the probe it covered only delays the compaction of the git stores, which is none of the risks.
- The transient re-step row of `TestReadRun`: `battenshed.FinalizePastMerge` makes that decision, and `ReadRun` only passes the read on.
