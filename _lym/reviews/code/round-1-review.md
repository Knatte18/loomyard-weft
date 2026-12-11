---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/replay.go#replayCorrectsBody
    summary: The replay lets every replayed body change through the record lock, including one whose local write was judged before the project record existed and so never had its writer checked.
    fix: "In internal/boardengine/replay.go, delete the replayCorrectsBody constant and its doc comment. In changeEntry, pass ProjectRecordHeld(before) as checkRunLocks' last argument, since before is the entry as the parent commit held it and the local write was judged against that state: only when it was already record-held did the local write run the writer check. In removeEntry, pass false, since a removal of the project is refused by BeamRunLockedError before the body check and dropReferences changes no body. Update the last added sentence of the ProjectRecordHeld paragraph in internal/boardengine/doc.go to say a replayed body change passes only when the entry was already record-held in the commit's parent, whose local write judged its writer. Add one row to TestFabricReplay (internal/boardengine/replay_test.go) for a local body edit made at running · Preflight and replayed onto an origin standing at running · Beam-Await, expecting it refused; unverified: that the table's fixture can set the project's status on origin apart from the local commit, which was not read."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-beams.md:214
    summary: The orch role contract still says the board refuses any edit of a beam project's body once its project record exists, so an orch keeps reaching for the decision-record workaround the change removes.
    fix: "Replace the line `The board refuses an edit of the project's body once its project record exists.` in contracts/orchrole/role-beams.md with a sentence saying that once the project record exists, the board takes an edit of the project's body only from the operator or an orch, as a correction of its wording that never reaches the record, made with `lym board upsert`; a change of scope still goes through `lym loom decision add` as the paragraph's opening states."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/siblings.go:160
    summary: The RecordWarning doc now says the warning names the ways to carry the edit into the record for the new case too, but the new warning says the edit never reaches the record and names the decision verb only for a scope change.
    fix: "In the RecordWarning field comment of UpsertResult in internal/boardengine/siblings.go, scope `It names the ways to carry the edit into the record.` to the stored-decision-record case, and add that for a held project record it names `lym loom decision add` for an edit that changes the project's scope."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/runlock_test.go:495
    summary: The runAgent constant and upsertBodyWarning helper were inserted between upsertLocked's doc comment and its function, so that comment now opens runAgent's doc and upsertLocked has none.
    fix: "In internal/boardengine/runlock_test.go, move the line `// upsertLocked returns an action upserting patch onto the entry \"locked\".` from above `const runAgent` to directly above `func upsertLocked`, so runAgent's doc opens with `// runAgent is ...`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomrecipe/pawlrecipe_test.go:132
    summary: The doc comment of TestPawlRecipe_BodyLocksFromRecordWrite still says the body takes no edit from Record-Write on, which the change makes false for the operator and an orch.
    fix: "In internal/loomrecipe/pawlrecipe_test.go, change `and the body takes no edit from Record-Write on.` to say the body takes no edit from a run's session from Record-Write on, only a wording correction from the operator or an orch."
---

### [MEDIUM] Replay waives the record lock for changes whose writer was never checked

**Location:** internal/boardengine/replay.go#replayCorrectsBody
**Issue:** `changeEntry` and `removeEntry` pass the constant `true` to `checkRunLocks`, justified by the claim that the local write already judged whether its writer may correct the body.
That holds only when the entry was record-held when the local write ran.
A body edit made locally while the project stood at `running · Preflight` passed with no writer check, since `ProjectRecordHeld` is false there.
If origin's project has since moved to Record-Write or later, the replay judges the change against origin's held status (`replay.go:832`).
Before this change that replay was refused; now a run agent's edit lands on a record-held body with no writer check and no warning.
`removeEntry` never needs the waiver: a removal of the project is refused first, and `dropReferences` changes no body.
No test covers a replayed body change on either side of the lock.

### [MEDIUM] Orch role contract still forbids every body edit

**Location:** contracts/orchrole/role-beams.md:214
**Issue:** The orch's own instructions say the board refuses an edit of the project's body once its project record exists.
The diff lets the operator or an orch correct the body (`runlock.go`, `board.go:218`), and `docs/overview.md` now says so, but an orch reading its role file keeps believing the edit is refused.
That leaves the Goal's case unchanged in practice: the orch falls back to the decision-record workaround the entry reports.

### [LOW] RecordWarning doc misstates the new warning

**Location:** internal/boardengine/siblings.go:160
**Issue:** The field comment now covers the held-project case, and its closing sentence says the warning names the ways to carry the edit into the record.
The new warning (`decision.go`, `bodyEditRecordWarning`) says the edit never reaches the record and names `lym loom decision add` only for a scope change.

### [LOW] Test helper doc comment displaced

**Location:** internal/boardengine/runlock_test.go:495
**Issue:** `upsertLocked`'s doc comment now sits above `const runAgent`, so `runAgent`'s doc opens with another symbol's sentence and `upsertLocked` at line 512 has no comment.

### [LOW] Pawl recipe test comment states the old lock

**Location:** internal/loomrecipe/pawlrecipe_test.go:132
**Issue:** The comment says the body takes no edit from Record-Write on, while `ProjectRecordHeld`'s doc and the board now admit the operator's or an orch's correction.

## Rejected

- `MergeTasks` and the `--record-file` upsert report no record warning on a held project's body change: neither path computes a `RecordWarning` for any case, before or after the diff, and the Goal does not ask for one; it is no gap this change opens.
- The beam orch's `RunLockedError` in the entry's Seen section: at `running · Beam-Await` a beam project is hold-free (`runlock.go`, `holdFreeProducers`), so that refusal cannot fire there on this code, and the Goal's "at least by the operator or by an orch" is met through the writer gate.
- The writer gate admits any orch thread, of any beam: that matches the board's other operator-or-orch gates (`queue.go` `MoveInQueue`, `park.go` `checkParkChanges`) and the Goal's "an orch on the operator's word".
- Not updating the record together with the body: the Goal offers it as one example, and the change description explains why it was left out.
- The added assertions on the refusal's text check a runtime error message's way forward, not static prose.
