---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#acceptIntoJudgeSnapshot
    summary: "--accept takes any text after the label as a path, so a moved HEAD, a typo, the halt line pasted whole or a path outside the checkout is recorded as accepted, the amendment commits, and the resume re-halts on the same text"
    fix: "In acceptIntoJudgeSnapshot, before the loop that records hashes, compute `changes, err := snapshot.Changes(d)` and build the set of change texts' paths it names (the part of each GuardChange.Text between `<label>: ` and the trailing ` was changed`/` was added`/` was deleted`). Refuse, writing nothing, a spec whose label and trimmed path name no current change, with a message of the form `drift amend refused: --accept %q names no change the judge guard finds now; way forward: name a path as the guard's halt names it, such as records:_lym/config/beam.yaml, and leave out the words after the path`. This refusal also covers a moved HEAD and a pasted halt line. In fileOf, also return false for a rel where `!filepath.IsLocal(filepath.FromSlash(rel))`, so `code:../x` and an absolute path are refused. Change the doc line `A moved HEAD cannot be accepted.` to say the spec must name a path the guard names now. Unverified: that Changes can run in the amend verb's deps; driftcli checkDeps would then need RecordsCommitsSince, RecordsFileAt, Checkouts, RecordsChangedSince and LockDecisionRecord wired as loomcli driftDeps wires them, which this review did not read in full. If that wiring is out of reach, refuse at least a spec whose file is absent on disk and not recorded in the snapshot's Changed, Untracked or Scratch maps, plus the IsLocal check. Add one row to the existing `accept is refused ...` table in amend_test.go for a pasted halt line `code: a.go was changed`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/amend.go#Amend
    summary: "The accept branch rewrites the judge snapshot before WriteRecords commits the amendment, so records that differ from their commit, or a failed commit, leave the accept in effect with no amendment recorded and the verb reporting failure"
    fix: "In Amend's `case len(req.Accept) > 0:` branch, refuse before acceptIntoJudgeSnapshot when `records.Mismatch` is true, with `drift amend refused: the records differ from their newest drift-records commit, so --accept would record nothing; way forward: lym drift amend <slug> --restore, then run --accept again`. Then split acceptIntoJudgeSnapshot into a pure step that returns the updated JudgeSnapshot without writing, called in the branch, and a write of that snapshot that runs only after `WriteRecords(...)` returns nil, at the end of Amend for the accept form. Keep the read of the snapshot under judgeSnapshotLock as now."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/checkoutstate.go#RecordsCommitsSince
    summary: "No test drives the real seams behind the reconcile exemption and the snapshot-head read, so a wrong path root, a reversed range, a broken subject-prefix match or an absent path not mapped to found=false brings Case 2 back while every engine test, all on fakes, still passes"
    fix: "Add one broad test in internal/fabricengine over a hermetic hub fixture (hubforge, per PATTERN-test-isolation; the exact constructor is unverified). Commit a records path such as `_lym/config/beam.yaml` with the subject `hubreconcile.WorktreeCommitSubjectPrefix + \"rev\"` and a second records commit with another subject. Assert that RecordsCommitsSince since the first head returns both commits newest first with the weft-root-relative path. Assert that RecordsFileAt returns the old content at the first head and found=false for a path absent there. Keep it at the tier the package's other git tests use."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/driftengine/verify.go#changedSince
    summary: "A change an earlier halt named that a later check drops by modification time, its content still differing, is listed under 'restored or accepted since the last check', which it was not"
    fix: "In changedSince, build the restored list from earlier halt texts that are in neither `texts` nor the full `changes` list Changes returned. Report earlier texts that are in `changes` but not in `texts` under their own phrase in the same lead, `left out as another process's since the last check: ...`. In driftengine/doc.go, extend the Bound line on modification times to say that a later write to the file by another process also takes the change off the judge."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/verifywindow.go#ReopenJudgeWindow
    summary: "On records that differ from their commit ReopenJudgeWindow returns nil, so a goto onto Drift-Recheck reports success while the old snapshot stays in force, and after --restore and resume the row re-checks it, which is Case 2's failure"
    fix: "In ReopenJudgeWindow, return an error instead of nil when `rec.Mismatch` is true and the session is open with its snapshot not yet lost, worded `drift: the records differ from their newest drift-records commit, so the judge's snapshot was not set aside; way forward: lym drift amend <slug> --restore, then run lym loom goto --to <row> again`. reopenJudgeWindowAfterGoto already wraps the error with the goto's own way forward. Change the doc line `So are records that differ from their commit, which the next pass names itself.` to describe the refusal."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/loomcli/gotoresume.go#gotoAdmitted
    summary: "The doc says the hook returns the first of the two steps' errors, but a park-mark error returns before the reopen runs, and the decode case's way forward is a goto to Ahead-Check, which never sets the snapshot aside"
    fix: "In gotoAdmitted, run both steps and join their errors: `parkErr := c.clearParkMarkAfterGoto(target); reopenErr := c.reopenJudgeWindowAfterGoto(target); return errors.Join(parkErr, reopenErr)`. Keep the doc line `It returns the first of those two steps' errors.` replaced by `It runs both and returns their errors joined.`. errors is already imported in gotoresume.go."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#acceptIntoJudgeSnapshot
    summary: "Accepting an untracked path updates its hash but leaves the snapshot's copy of the file at its old content, so the halt's way forward to restore an untracked path from the snapshot's copy restores content the guard still names"
    fix: "In acceptIntoJudgeSnapshot, for a `code` or `records` spec whose path the snapshot records as untracked, refresh the copy at `filepath.Join(d.JudgeSnapshotDir, judgeSnapshotUntrackedDir, label, filepath.FromSlash(rel))`: copy the accepted file there with copyFile when its hash is not absentHash, and remove the copy when it is. Do this in the same step that writes the snapshot (after the commit, per F2)."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/loomcli/driftwiring.go#recordsCommitsSince
    summary: "Any records commit whose subject opens with the reconcile prefix exempts every path it changed, so a commit made with that subject by hand exempts any records path, the decision record or expected.yaml included, from the judge guard"
    fix: "In recordsCommitsSince, set ConfigReconcile only when the subject opens with hubreconcile.WorktreeCommitSubjectPrefix and every path of the commit lies under the worktree's config directory, the directory configengine.ConfigFileRel(module) paths sit in, joined below the location's anchor relative to the weft root. Unverified: the exported name of that directory in configengine, and whether a judge session may run lym fabric commit with its own message; if no such name is exported, add one there as a named constant per PATTERN-code-conventions."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/verify.go:95
    summary: "The up-front seam checks of DriftVerify and of the shedrecipe Drift-Verify row list RecordsChangedSince but not RecordsCommitsSince or RecordsFileAt, which the judge guard now requires, so a wiring that lacks them fails only mid-run"
    fix: "Add `seam{\"RecordsCommitsSince\", d.RecordsCommitsSince != nil}` and `seam{\"RecordsFileAt\", d.RecordsFileAt != nil}` after the RecordsChangedSince seam in verify.go's requireSeams list. Add `{\"Drift.RecordsCommitsSince\", d.RecordsCommitsSince}` and `{\"Drift.RecordsFileAt\", d.RecordsFileAt}` after `{\"Drift.RecordsChangedSince\", d.RecordsChangedSince}` in internal/shedrecipe/entries_drift.go."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/gotoresume_test.go#TestGotoAdmitted_SetsAsideInterruptedRuns
    summary: "No test drives the goto hook's reopen, so a broken target filter keeps the old snapshot silently and a missing seam fails every goto onto a drift row after its move is written; the only row calls the hook with Darn-Write"
    fix: "Add one test that runs the hook with target loomshed.NameDriftRecheck over a hermetic pair (hubforge; constructor unverified) whose committed drift scope record holds an open judge session, and assert that the committed scope record then holds snapshot_lost true. The existing table's temp-dir location has no repository, so the row cannot join it."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/driftengine/verify_test.go#TestDriftVerify
    summary: "No flow test runs a judge ask's idle span through the guard, so a break in passing the seat or spawn id to judgeChanges brings Case 1 back while TestJudgeChange and TestJudgeAskSpans still pass"
    fix: "Add one subtest to the guard rows of TestDriftVerify. Record an open ask for the judge spawn's seed through burlerengine.RecordParentAsk on the fixture's JudgeParent files, edit a.go with writeTestFileAt dated inside that ask's span, and assert requireDone(f)."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/driftengine/amend_test.go:154
    summary: "The subtest is still named for three flags while AmendRequest.Check now names four forms"
    fix: "Rename the subtest to `a request with none or two forms is refused naming every flag before anything is read`, and add `--accept` to the fragments it asserts the refusal names."
  - id: F13
    severity: NIT
    class: design
    origin: handler
    location: internal/fabricengine/checkoutstate.go#RecordsCommit
    summary: "RecordsCommit.SHA is set but no caller reads it, and SHA and Subject carry no doc comment"
    fix: "Delete the SHA field and its assignment in RecordsCommitsSince, and give Subject a doc comment: `// Subject is the first line of the commit's message.`."
---

### [MEDIUM] --accept records any text as an accepted path

**Location:** `internal/driftengine/judgesnapshot.go#acceptIntoJudgeSnapshot`

**Issue:** `fileOf` checks only the label and a non-empty path.
`--accept "code: HEAD moved from ..."`, a typo, `--accept "code: a.go was changed"` (the halt line pasted whole, which the way forward's "the path as this message names it" invites) and `code:../x` are all hashed and recorded.
A missing file is recorded as absent.
The amendment commits and the verb succeeds, but nothing the guard names changes, so the resume re-halts with "restored or accepted since the last check: none".
That is the re-halt loop the task set out to end.
The doc's "A moved HEAD cannot be accepted" holds only because the accept has no effect; nothing refuses it.
A path outside the checkout is then hashed on every check.

### [MEDIUM] The accept writes the snapshot before its amendment commits

**Location:** `internal/driftengine/amend.go#Amend`

**Issue:** `acceptIntoJudgeSnapshot` writes the snapshot file, and then `WriteRecords` runs.
When the records differ from their commit, `WriteRecords` refuses (recordsguard.go:157).
When the commit fails, `scope.json` already holds the amendment, uncommitted.
Either way the verb reports failure, yet the guard already passes the path, and no amendment records it.

### [MEDIUM] The reconcile exemption's real seams have no test

**Location:** `internal/fabricengine/checkoutstate.go#RecordsCommitsSince`

**Issue:** The engine rows in `judgesnapshot_test.go` drive `RecordsCommitsSince` and `RecordsFileAt` through fakes, and `verify_test.go` stubs both to nothing.
Nothing checks that the weft walk returns weft-root-relative paths over the right range.
Nothing checks that the subject-prefix match marks the reconcile's commit, or that an absent path reads as found=false.
These are the parts Case 2's fix rests on.

### [LOW] A change dropped by time is reported as restored or accepted

**Location:** `internal/driftengine/verify.go#changedSince`

**Issue:** The restored list holds each earlier halt text missing from `texts`.
`texts` now leaves out changes dropped by modification time, so a file whose judge-made content still differs, but which another process wrote after the halt, is reported as restored or accepted.
The package doc's bound names only a process that sets a time back, not a later write that takes the change off the judge.

### [LOW] A goto over mismatched records keeps the old snapshot silently

**Location:** `internal/driftengine/verifywindow.go#ReopenJudgeWindow`

**Issue:** `ReopenJudgeWindow` returns nil on `rec.Mismatch`.
The goto then reports success, and the operator gets no word that the snapshot stayed.
After `--restore` and `lym loom resume`, Drift-Recheck checks the old snapshot again.

### [LOW] The goto hook skips the reopen on a park-mark error

**Location:** `internal/loomcli/gotoresume.go#gotoAdmitted`

**Issue:** The doc says the hook "returns the first of those two steps' errors", but a park-mark error returns before the reopen runs.
The decode case's way forward is a goto to Ahead-Check, which never sets the snapshot aside.

### [LOW] An accepted untracked path keeps its old snapshot copy

**Location:** `internal/driftengine/judgesnapshot.go#acceptIntoJudgeSnapshot`

**Issue:** `record` updates the untracked hash, but the copy under the snapshot's `untracked` directory keeps the content from before the accept.
The halt's way forward, "restores ... an untracked path from the snapshot's copy", then writes back content the guard names as changed.

### [LOW] The reconcile exemption trusts a subject anyone can write

**Location:** `internal/loomcli/driftwiring.go#recordsCommitsSince`

**Issue:** A commit is marked as the reconcile's by its subject prefix alone, and the exemption covers every path that commit changed.
The reconcile's own commit changes only worktree config files (walk.go `files`).
A records commit made by hand with that subject would still exempt any path, the decision record and expected.yaml included.

### [LOW] Drift-Verify's seam checks miss the two new seams

**Location:** `internal/driftengine/verify.go:95`

**Issue:** `JudgeSnapshot.Changes` now requires `RecordsCommitsSince` and `RecordsFileAt`.
The up-front `requireSeams` list of `DriftVerify` and the shedrecipe row's list (`entries_drift.go:187`) were not extended, so a wiring that lacks either seam passes construction and fails at the first guard check.

### [LOW] The goto hook's reopen has no test

**Location:** `internal/loomcli/gotoresume_test.go#TestGotoAdmitted_SetsAsideInterruptedRuns`

**Issue:** `ReopenJudgeWindow` is tested only with the engine fixture's full deps.
The hook's target filter and its `driftRecordsDeps` plus `driftRecordsCommit` wiring are reached by no test.

### [LOW] No flow test runs an idle ask span through the guard

**Location:** `internal/driftengine/verify_test.go#TestDriftVerify`

**Issue:** `TestJudgeChange` takes the idle spans as an argument, and `TestJudgeAskSpans` stops at the span list.
The call `judgeChanges(d.JudgeParent, changes, mark, now)` that joins them, which Case 1's fix rests on, is reached by no row with an ask.

### [LOW] An amend subtest is still named for three flags

**Location:** `internal/driftengine/amend_test.go:154`

**Issue:** The subtest name says "naming the three flags", but `amendForms` now names four.

### [NIT] RecordsCommit.SHA is unused

**Location:** `internal/fabricengine/checkoutstate.go#RecordsCommit`

**Issue:** `recordsCommitsSince` reads only `Subject` and `Paths`.
`SHA` is set and never read, and neither `SHA` nor `Subject` has a doc comment.

## Rejected

- code-scope's NIT that the goto hook also covers Drift-Verify: Drift-Verify runs the same guard over the same session, so a goto onto it would meet Case 2's failure in the same way. Covering it is part of the Expected point, not extra scope.
- code-tests' LOW to move the `AtABlockedWriterRow` accept refusal into the admission table: that table runs the Discard form alone (amend_test.go:383-404), so it does not cover the Accept form's own admission rule.
- code-correctness' MEDIUM that a judge edit is lost once another process writes the file later: the flow row `NoLiveChairTellsALaterWriteAsAnotherProcesss` pins this on purpose. The content the guard then finds is the later process's, which the board entry's Expected point leaves off the judge. The misleading report this leaves is kept as F4.

## Focus notes

Every focus entry was driven, with these verdicts:

- The reconcile commit lands on the weft: `Fabric.Commit` routes paths to warp and weft, and `_lym/config/` is records-side. The subject match is F8.
- The `base` fallback leaves code paths unchanged, since their base is nil. An untracked records path absent at the snapshot head is still named as added.
- The `uncommitted` test catches an edit the judge leaves uncommitted after the reconcile's commit.
- The window bounds hold:
  - A start stamp cut to the second is never later than the real start.
  - A zero `AnsweredAt` or `Deadline` gives an empty span, which drops nothing.
  - A drop by time that is later reported as restored is F4.
- `driftRecordsDeps` plus `CommitWithTrailers` gives `ReadRecords` and `WriteRecords` every seam they need.
- The dobby and the reconcile already agree: `dobbyengine/reinterpret.go:140` maps `true` to `halts`, and `config.go:360` refuses a boolean naming the level.
- The verify_test rows that now expect a pass assert what the Expected point asks for, with literal values. None is a loosened check.
- The `one-way` door and the `drift` blast radius hold:
  - The goto change acts only on drift rows.
  - `hubreconcile` gains only a constant.
  - The `scope.json` change is the additive `accepted` field.
