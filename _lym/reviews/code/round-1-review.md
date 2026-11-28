---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-affected-set"
    location: "internal/fabriccore/pushside.go:225"
    summary: "The core repeats as literals two names the engine declares as constants: the --discard-work flag (the merge 98be3b800 resolution dropped DiscardWorkFlag) and the refs/remotes/origin/ prefix."
    fix: "In internal/fabriccore/pushside.go add a field DiscardWorkFlag string to PushBoardFacts, and build the way forward of the !board.OriginFound case as `--reset --` followed by that field. Fill it from the constant DiscardWorkFlag in pushJob.refuseUnseededBoard (internal/fabricengine/pushclassified.go, package fabricengine, same package as the constant), and set it in the board() helper of internal/fabriccore/pushside_test.go. For the ref: the engine's ActionRefDelete runner ignores Action.Ref (it calls dropTrackingRefOfEndedBranch), so drop the Ref from that Action in judgePushOrigin and change the `ref_delete` expectations in pushside_test.go to match; if the Ref is kept, pass the remote name in as a PushSideFacts field filled from originRemoteName."
  - id: F2
    severity: BLOCKING
    class: design
    origin: "lens:code-affected-set"
    location: "internal/boardengine/originreconcile_integration_test.go:136"
    summary: "The moved tests restate shared test support: entryOf and branchOf copy fabric's helpers of those names, and entry, newHub, publishBoard, reconcile and entryOf are redeclared per test function in boardengine."
    fix: "Add pure lookups over fabriclayout.OriginReport to internal/testkit/fabrickit (it may import fabriclayout): EntryOf(report, slug) (fabriclayout.EntryOutcome, bool) and BranchOf(report, repo, branch) (fabriclayout.BranchOutcome, bool), with no assertion in the kit, and update the kit's doc.go. Use them in place of entryOf and branchOf in internal/fabricengine (originreconcilemoves_integration_test.go, originreconcile_integration_test.go) and in the boardengine closures. In package boardengine_test declare the entry-JSON builder once, in originreconcile_integration_test.go, and use it from pushreplay_integration_test.go too; fold the second copies of publishBoard, reconcile and newHub into one declaration each, or inline them."
  - id: F3
    severity: BLOCKING
    class: design
    origin: "lens:code-scope"
    location: "internal/boardengine/originreconcile_integration_test.go:699"
    summary: "The PairMayBeAbsent row puts a hand-written Teardown func with a scripted empty reply in the seam pairteardown fills in production."
    fix: "In that row build the seams with a teardownRecorder (recorder.seams(t, h)), replace only OwnerOf with ownerOf(nil), and after the reconcile fail the row when recorder.calls is not empty. Delete the hand-written Teardown func."
  - id: F4
    severity: BLOCKING
    class: design
    origin: handler
    location: "internal/boardengine/originreconcile_integration_test.go:455"
    summary: "ownerOf hands pairteardown.OwnerReader a hand-written parentOf map, standing in for hubgeom.ParentOf; PATTERN-test-stand-ins outranks card 12, which asked for it."
    fix: "Pass a parentOf that calls hubgeom.ParentOf(h.Location, slug) (package boardengine_test is external, so the import makes no cycle). Keep the fixed identity, which is an id source the pattern admits. For the beam-member row, make the task's origin record name the beam through the real writer: add the beam pair first and the task pair under it, so hubgeom.ParentOf answers beam. Unverified: which hubforge or Topology.Add call adds a pair under another pair; I did not read it."
  - id: F5
    severity: BLOCKING
    class: scope
    origin: "lens:code-scope"
    location: "internal/fabriccore/failedpush_test.go:286"
    summary: "Fabric's test code grows (fabricengine, fabriccore and fabriccli together +2146/-1960), against the added entry and the acceptance criterion that this part's fabric test code shrinks."
    fix: "Cut duplicate and near-duplicate fabric tests until `git diff --numstat` over the range shows fabric's test lines clearly shrinking, and list each cut with its remaining holder in the commit message. Candidates read: (a) TestFailedPushWayForward's rows that take one branch with only the side changed (the Deferred and Transport rows for code, records, prime records and Bolt all reach the default case; keep one per distinct PushStep form, and likewise one or two of the Auth rows); (b) the core row InvalidAnchorMarkerFallsBackToTheRoot, which reads no marker in the core; (c) the Anchored* rows held in both fabriccore and fabricengine TestFailedPushRecord: keep in the engine only what pins verbDirsOf's two reads and the invalid marker, and delete the other copies; (d) the NoRecord and Corrupt rows held in both TestDescribePushLockHolder tests: keep one tier each. Under the added entry a deletion needs no proof, a kept test needs a rule it alone guards. Add the F6-F8 coverage as rows or assertions in existing tests, not as new tests."
  - id: F6
    severity: MEDIUM
    class: design
    origin: "lens:code-tests"
    location: "internal/fabricengine/originreconcile.go#judgeBranch"
    summary: "Deleted integration rows were replaced by core rows over made-up facts, leaving engine reads and wiring unheld: the rewritten reflog read, the move record, the teardown error and the ahead and held ancestry reads."
    fix: "Hold each engine read in an existing tier1 test. (1) Rewritten: add to a kept TestReconcileOrigin_Judge rewound row, or to TestReconcileOrigin_Snapshot, an orphan-history force-push with an assertion that the code branch reads rewritten. (2) Move record: in a kept TestReconcileOrigin_Moves row, stand a record with writeMoveRecord (moverecord_helper_test.go) and assert state anchor_stopped and WayForward equal to MoveWayForward (originreconcilemoves.go, the MoveAnchorStopped case). (3) Teardown error (`report.Error = err` in originreconcileended.go's SeamTeardown runner): without it a failed teardown reads removed; hold it in internal/boardengine's TestReconcileOrigin_EndedRuns by making the real teardown fail through the state it reads (unverified: which state makes pairteardown's removal return an error rather than busy; I did not read it). (4) TestTipsOnOrigin keeps only rows expecting true and TestRunCommitsAhead no tracked-and-unpushed row: add one unpushed commit step to a kept row of each, asserting TipsOnOrigin false and RunCommitsAhead true."
  - id: F7
    severity: MEDIUM
    class: design
    origin: "lens:code-tests"
    location: "internal/fabriccore/failedpush_test.go:230"
    summary: "BranchStopWayForward has no row for a diverged code branch or for a gone branch, with or without a slug, although the commit claims FailedPushWayForward rows hold those lines."
    fix: "Add three rows to the stops table in TestFailedPushWayForward (internal/fabriccore/failedpush_test.go), calling BranchStopWayForward with literal expected text: BranchDiverged on a prime code branch (ends in `git push` in the worktree), BranchGone with a Slug (the gone way forward), and BranchGone with no Slug (`origin no longer has branch ...; run ... to publish it again`)."
  - id: F8
    severity: MEDIUM
    class: design
    origin: "lens:code-tests"
    location: "internal/fabriccore/pushside_test.go:245"
    summary: "The two unreachable-origin rows of TestPushSide expect the same trace and verdict because the harness discards waits and rereads, so neither fails if the lookup never retries or SingleAttempt is ignored."
    fix: "In TestPushSide's originDown branch append each wait the rule lists to the trace (`wait <delay>`). Expect UnreachableOriginIsLookedUpOncePerDelayThenRecorded to trace the origin read, wait 1s, wait 2s, and SingleAttemptReturnsAnUnreachableOriginAtOnce to trace the origin read alone."
  - id: F9
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/fabricengine/handover.go:226"
    summary: "The parse-failure errors of a status record no longer name the status file, and pairteardown's also drops tip and repository, so the printed errors differ from the base (D5)."
    fix: "Have originStatusBytesAtTip (internal/fabricengine/originreads.go) also return the statusPath it read, and word originStatusAtTip's error and readCodeTipAt's codec error as `parse <statusPath> at <tip> in <recordsRoot>: ...`; OriginRunStatus discards the extra value. In internal/pairteardown/runread.go, which gets bytes only, name the record's tree path from shedrun.TreeRunFileRels(slug) in the childOnOrigin error."
  - id: F10
    severity: LOW
    class: design
    origin: "lens:code-tests"
    location: "internal/fabriccore/pushside_test.go:196"
    summary: "The unseeded-board refusals over FetchErr, CompareErr and RecordsBranchErr and a Bolt side's NamespaceErr return have no test row."
    fix: "Add four rows to TestPushSide: board() with FetchErr, CompareErr and RecordsBranchErr each set to boom, asserting a wantRefusal fragment of that case's own text, and a Bolt side with NamespaceErr set, asserting a PushVerdictReturn whose Err is boom."
  - id: F11
    severity: LOW
    class: design
    origin: "lens:code-tests"
    location: "internal/fabriccli/requiredseams_integration_test.go#TestInstallRequiredSeams"
    summary: "Nothing asserts the installed Reserved adapter against shed, although D13's criterion asks a test per adapter."
    fix: "In TestInstallRequiredSeams, after InstallRequiredSeams, write a run status under shedrun.SelfRunID at the prime's runs root and assert that a hub-scope ReconcileOrigin report holds no entry for it, or assert the same through an existing reconcile report in that test. Unverified: whether a hub-scope reconcile there reaches recordedRuns with a Bolt origin head and no replayer; I did not run it."
  - id: F12
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/fabricengine/doc.go:302"
    summary: "The engine and shed docs claim fabric reaches run records, locks and status records only through the seams, while other fabric files still import shedrun and shedengine and decode shed status."
    fix: "Limit the sentence under `# Required seams` in internal/fabricengine/doc.go to the push and origin reads and the reconcile, and limit `so fabric holds only the record's bytes` in internal/shedengine/doc.go's `# The status codec` to those readers."
  - id: F13
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/fabricengine/doc.go:694"
    summary: "The snapshotReader field list omits the supplied seams, and fabriccore's package doc omits the origin-record, beam-mark and remote-only rules."
    fix: "Add `which required seams are installed` to the `The fields are:` list in internal/fabricengine/doc.go, and one paragraph to internal/fabriccore/doc.go naming the origin record, beam mark and remote-only read rules."
  - id: F14
    severity: NIT
    class: consistency
    origin: handler
    location: "internal/fabriccore/pushside.go#PushSideFacts"
    summary: "PushSideFacts.AfterRecords, Ceiling, Landings, OwedUnrecorded and RunSlug and PushJudgmentFacts.OriginTip are filled by the engine and read by no rule."
    fix: "Delete those six fields and their assignments in pushJob.readSide and pushJob.failRejection (internal/fabricengine/pushclassified.go)."
  - id: F15
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: "internal/fabricengine/pushclassified.go#pushJob.sleep"
    summary: "The two retry warnings became one `push failed, retrying` with no attempt field, so the trace no longer says which loop ran or how far it got."
    fix: "In pushJob.sleep pick the message by the last non-wait outcome (a push gives `push failed in transit, retrying`, the retry seam call gives `rejected push retried`) and log an attempt counter, or log those from the two runners' side with the counter they hold."
---

### [BLOCKING] Core repeats names the engine holds as constants

**Location:** `internal/fabriccore/pushside.go:225`, and the `ActionRefDelete` in `judgePushOrigin`

**Issue:** The parent side of merge `98be3b800` built the way forward from `DiscardWorkFlag` (`internal/fabricengine/clone.go:46`).
The resolution moved the text to the core and spells `--reset --discard-work`.
The same file spells `"refs/remotes/origin/"`, while the engine holds `originRemoteName`.
`PATTERN-code-conventions` "Named constants" bars a repeated literal.
The rest of the parent change is kept: the flag spelling, the refusal with no failed-push record and the fetch before the comparison.

### [BLOCKING] Shared test support restated per package

**Location:** `internal/boardengine/originreconcile_integration_test.go:136`, `:496`, `:506`

**Issue:** `entryOf` and `branchOf` repeat fabric's helpers (`originreconcilemoves_integration_test.go:79`, `originreconcile_integration_test.go:173`).
Several closures are also declared again in each test function.
`PATTERN-test-isolation` says support two packages use lives in one kit, never duplicated, and card 12 says the same.

### [BLOCKING] Scripted teardown seam

**Location:** `internal/boardengine/originreconcile_integration_test.go:699`

**Issue:** The row hand-writes `Teardown`, returning an empty report after `t.Errorf`.
Production fills that seam from `pairteardown`.
The added card 12 entry asks for a recording wrapper over the real seams with no scripted replies, and `PATTERN-test-stand-ins` bars the stand-in.

### [BLOCKING] Hand-written parent lookup

**Location:** `internal/boardengine/originreconcile_integration_test.go:455`

**Issue:** `parentOf` returns `parents[slug]`, where production calls `hubgeom.ParentOf` (`internal/pairteardown/originseams.go:50`).
The test keeps passing if the real lookup changes what it answers.
Card 12 asked for this form; the constraint wins over the card, and I say so here as the constraints section requires.

### [BLOCKING] Fabric's test code does not shrink

**Location:** `internal/fabriccore/*_test.go`, `internal/fabricengine/*_test.go`

**Issue:** `git diff --numstat` over the range gives `fabricengine` +357/-1960, `fabriccore` +1640 and `fabriccli` +149.
Another +1241 lines went to `internal/boardengine`.
The added entry says review raises a part whose test code grows or barely shrinks.

### [MEDIUM] Engine reads left unheld by the deletions

**Location:** `internal/fabricengine/originreconcile.go` (`judgeBranch`), `originreconcilemoves.go` (`move`), `originreconcileended.go` (`reconcileEnded`), `pusherreads.go` (`readLocalBranch`)

**Issue:** Each of these can break with fabric's tests green, because the remaining holder sets the fact by hand.
D5 and D6 ask that a deleted assertion keep a holder.
The `Loosened-Check` trailers of `5186a6dab` and `7ca4a2f31` give no measured cause for the rewritten and move-record losses; they state that only the verdict is held.

### [MEDIUM] Stop way forwards without a row

**Location:** `internal/fabriccore/originjudge.go` (`BranchStopWayForward`)

**Issue:** The stop rows cover a rewritten branch, an anchor-stopped prime and a dirty records branch.
The commit names `FailedPushWayForward` rows for the diverged and gone lines, which do not call this switch.

### [MEDIUM] Vacuous retry rows

**Location:** `internal/fabriccore/pushside_test.go:245`

**Issue:** The harness runs the waits in an inner loop that records nothing.
A rule that records the transport failure on the first lookup passes the row named `LookedUpOncePerDelay`.

### [LOW] Parse errors lost the file name

**Location:** `internal/fabricengine/handover.go:226`, `internal/pairteardown/runread.go`, `internal/fabricengine/originreads.go` (`readCodeTipAt`)

**Issue:** The base said `parse <statusPath> at <tip> in <root>`.
The new texts name the slug, and `pairteardown`'s names neither tip nor repository.

### [LOW] Unseeded-board and namespace paths untested

**Location:** `internal/fabriccore/pushside.go` (`UnseededBoardRefusal`, `stepPush`)

**Issue:** Three refusal cases and the Bolt side's unrecorded namespace error have no row.

### [LOW] Reserved adapter untested

**Location:** `internal/fabriccli/requiredseams.go:17`

**Issue:** The installer test covers the paths, the codec and the run lock, not `Reserved`.

### [LOW] Docs claim more than was cut

**Location:** `internal/fabricengine/doc.go` (`# Required seams`), `internal/shedengine/doc.go` (`# The status codec`)

**Issue:** `upstreamrun.go`, `codetipsettle.go`, `takeover.go` and `handover.go` still decode shed status, and other files still take paths from `shedrun`.

### [NIT] Doc lists omit new parts

**Location:** `internal/fabricengine/doc.go`, `internal/fabriccore/doc.go`

**Issue:** The reader's field list and the core's rule summary each miss an addition of this diff.

### [NIT] Unread snapshot fields

**Location:** `internal/fabriccore/pushside.go` (`PushSideFacts`, `PushJudgmentFacts`)

**Issue:** No rule reads them.
Card 7 lists the options as ones "the rules read".

### [NIT] Retry log lines merged

**Location:** `internal/fabricengine/pushclassified.go` (`pushJob.sleep`)

**Issue:** The base logged two distinct warnings, each with an attempt number.

## Rejected

- `installRunRecordPaths` in `pushdeferral_integration_test.go` as a stand-in (code-affected-set F3): its tests never call those functions, so they are values the code never interprets, which the pattern admits; D13 and card 7 ask for it.
- Hand-written status records in `originreads_integration_test.go` and `boltreplayers_integration_test.go` (code-scope 2): the first compares bytes nothing interprets; the second only relocates, from the `movesPair` template into one row, a standing `writeStatus` write, so no stand-in is added.
- No tier1 snapshot seam test for the ended-teardown flow (code-scope 5): card 10, which carries D6 for that flow and passed plan review, names the core table and the real-hub tests as its holders.
- `Reserved`, `childOnOrigin` and `runRecorded` error paths untested (code-tests F8): the two decode wrappers add no branch beyond an error return over parsers that have their own tests; `Reserved` is kept as F11.
- All ended runs are now read before the first teardown (handler): card 10 makes these reads the rule's pre-lock phase.
- Reconcile verdicts are now computed after the remote-refs locks are released (handler): every fact they read is read under the locks, so the verdict is the same.
