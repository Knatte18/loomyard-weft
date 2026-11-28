---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/findingtext.go#isFrictionNote
    summary: A committed friction note deleted since Master spawned counts as changed and is now kept as written, so accept-audit accepts the deletion and the way forward drops the restore that would bring the note back.
    fix: "Make the keep apply only to a note present in the worktree. Rename isFrictionNote to isKeptFrictionNote and, after the PathWithin check, return false when os.Lstat(canon) reports os.ErrNotExist (os is already imported in findingtext.go); return any other Lstat error. Its doc says it reports whether path lies under geom.FrictionDir and exists. Update both callers (splitRecordsSidePaths in findingtext.go and pendingPathsWayForward in runlevel.go), so a deleted note stays in changed/recordsChanged and takes the restore step, which re-creates it. In TestAcceptPendingAudit_RecordsSidePath (internal/websterengine/suspect_test.go) add a row DeletedFrictionNote: path _lym/loom/friction/committed.md, frictionDir true, the DeletedAfterTheBase after func, wantRefusal restore."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/websterengine/suspect_test.go#TestAcceptPendingAudit_RecordsSidePath
    summary: No row covers a pending set that holds a changed friction note and a changed non-friction records-side path, the case the amended entry names (keep the note, restore only the other paths); no row covers a friction path with no recorded base either.
    fix: "Add to TestAcceptPendingAudit_RecordsSidePath an optional field extra (a second records-side path written with write before the call and appended to the finding's Paths). Add row MixedFrictionAndRecord: path _lym/loom/new.md, extra _lym/loom/friction/webster-master.md, write new, frictionDir true, wantRefusal restore; also assert that neither the refusal nor the pending way forward contains the extra path in the restore step (fmt.Sprintf(restore, tt.path, base) already pins the restore names only tt.path; add a check that the pending way forward contains tt.extra plus kept). Add row NoBaseFrictionNote: path _lym/loom/friction/committed.md, write edited, noBase true, frictionDir true, wantRefusal reset."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/websterengine/runlevel.go#pendingPathsWayForward
    summary: The amended entry asks to fix a bug (a way forward that deletes a friction note), and no commit of the range carries a Root-Cause trailer.
    fix: "On the commit that fixes this round's findings, add a trailer such as: Root-Cause: pendingPathsWayForward and AcceptPendingAudit judged a changed path under the friction directory like any other records-side path, so the way forward restored it to MasterRecordsBase, deleting a note that commit lacks, and accept-audit refused until it did. Change no code for this finding."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/websterengine/auditledger.go:174
    summary: When accept-audit refuses a set that also holds a changed friction note, its refusal restores only the other paths and never names the note as kept, while the pending way forward does; the amended entry asks the way forward to name keeping the note.
    fix: "Have splitRecordsSidePaths (internal/websterengine/findingtext.go) also return the kept friction paths (rest, changed, kept []string). In AcceptPendingAudit, when the call refuses and kept is non-empty, append a part fmt.Sprintf(\"%s %s\", strings.Join(kept, \", \"), noteKeptFriction) before the records restore part. Extend F2's MixedFrictionAndRecord row to assert the refusal contains tt.extra plus \": \" or the kept note text."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/webstergeom_test.go#TestWebsterGeometry
    summary: TestWebsterGeometry pins every other directory field but not the new FrictionDir, so dropping it from the hub geometry would silently restore the deleting way forward in production.
    fix: "In TestWebsterGeometry add, beside the VerifyDir check: if want := loomengine.LoomFrictionDir(l); got.FrictionDir != want { t.Errorf(\"WebsterGeometry(l).FrictionDir = %q; want %q\", got.FrictionDir, want) }. loomengine is already imported in that test file (it calls loomengine.DiscussionDecisionRecord)."
---

### [MEDIUM] A deleted committed friction note is accepted as kept

**Location:** `internal/websterengine/findingtext.go#isFrictionNote`, used at `findingtext.go:238` and `runlevel.go:1313`.

**Issue:** `recordsSideStatus` reports a note the base commit holds and the worktree lacks as changed (absence compared as content).
`isFrictionNote` resolves a missing path through its nearest ancestor, so it reports true, and both callers now keep it "as written".
The keep's own rationale (the restore would delete a note the base lacks) does not hold for a deletion: there the restore re-creates the note.
So the diff waves through the loss of a friction note, the outcome the entry exists to prevent, and the note text misdescribes it.

### [MEDIUM] The mixed friction and non-friction case has no test row

**Location:** `internal/websterengine/suspect_test.go#TestAcceptPendingAudit_RecordsSidePath`.

**Issue:** Every row carries one path.
The amended entry's wording is "keeping the note and restoring only non-friction paths", and nothing pins that a set holding both restores only the non-friction path.
The summary's claim that a friction path with no base takes the reset route is also unpinned with `FrictionDir` set.

### [MEDIUM] No Root-Cause trailer on a bug fix

**Location:** `internal/websterengine/runlevel.go#pendingPathsWayForward`.

**Issue:** The rubric requires a `Root-Cause:` trailer when a decision record alone asks to fix a bug.
The board entry is labeled `bug`, the parent's added entry names "the remaining real defect", and `git log c6f99cd15..HEAD` shows no trailer on any of the three commits.

### [LOW] accept-audit's refusal does not name the kept note

**Location:** `internal/websterengine/auditledger.go:174`.

**Issue:** `splitRecordsSidePaths` drops the friction path without returning it, so a refusal over a mixed set names only the restore of the other paths.
The pending way forward and the refusal then disagree on what they tell Master about the note.

### [LOW] Hub geometry's FrictionDir is unpinned

**Location:** `internal/hubgeom/webstergeom_test.go#TestWebsterGeometry`.

**Issue:** The test is the one place each hub `Geometry` directory is pinned against its owner's accessor, and it omits the new field.
Every websterengine row sets `FrictionDir` by hand, so none would catch the hub wiring dropping it.

## Rejected

- Accepting a changed friction note in accept-audit is unlicensed scope: rejected, since the entry's Seen names accept-audit's refusal as part of the defect and a way forward ending in accept-audit strands Master if it still refuses.
- The help text cuts in a58184bba lose information: rejected, since `maxLongBytes` (`cmd/lym/clitree_test.go:169`) forced them, and the dropped clauses (what `reset --to last-batch-head` does, a repeated call being harmless) are restated by the reset verb's own help and the remaining "succeeds with an empty accepted list".
- The friction directory itself, or a non-note file under it, counting as a friction note: rejected as a finding, since the keep is directory-scoped by design and a finding naming the directory is not a case the audit produces.
- Merge danger: the `two-way` call holds; the diff changes no record or board format, no config meaning, deletes nothing and pushes nothing, and the blast radius `webster` covers the hub geometry field it adds.
- The summary's account of the reported finding's origin (an old binary, admission already on main) agrees with the parent's added entry.
