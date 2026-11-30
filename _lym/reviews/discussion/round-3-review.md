---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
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
findings:
  - id: F7
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:100
    summary: "A batten run's own halt is never chased or posted. The stall chase reads a run only while its batten status is running (internal/dobbyengine/severe.go:193-197), and its halt reading is the task pair's stop record alone (internal/battencli/dobbynotice.go:168-188). A batten run blocked or failed at Worktree-Create, Land or Worktree-Teardown stamps its facts on the prime's stop record (internal/battencli/drive.go:374-381), which the dobby never reads. So line 100's claim that a stamped halt stays the existing chase's or lym's is false for it, one stamped settle: operator is never posted to the operator, and D3's closing claim that the chase covers the halt is false for batten, which wires no hand-over seam (drive.go:276-387). The Goal and the entry's sweep of every run in flight are not met."
    fix: "In D5 of _lym/discussion/decision-record.md, add that the stall chase also reads each run whose batten status is blocked or failed, with no cancel under way and no pause: its halt facts come from the batten run's stop record in the prime (shedrun.StopRecordFile and StopRecordLock over the prime and the slug, read as childHalt in internal/battencli/dobbynotice.go reads the pair's), its driver lock is the prime's (RunView.DriverLockHeld), and D4 reads the batten run's own arbiter directory too. An unstamped or settle: orch batten halt is chased after beam.halt_chase_min and laddered as a severe kind; a settle: operator one gets lym's severe post. Say in Scope that this widens which halts the existing chase and severe post read, since Out says they stay as they are. In D3, say batten wires no hand-over seam, so its driver hands back and this chase covers the halt. Add AC rows: a batten run blocked at Land with no stamp is chased; one stamped settle: orch is chased; one stamped settle: operator is posted."
  - id: F8
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:345
    summary: "D3's hand-over cannot work for the tackler. TacklerCall writes the attempt record before it renders its prompt (internal/sheddriver/tackler.go, settleFresh: WriteTacklerAttempt then RenderTacklerPrompt), and D2 reorders only the arbiter. A newer-copy refusal therefore leaves an attempt with no strand and no verdict. The hand-over writes a hand-over settle record and no hand-back one, so the successor reads the attempt as open (Closed counts hand-back records only), finds no live tackler and hands back 'the tackler left no verdict'. The stop is never judged, one tackler spawn is spent, and the acceptance case at this line passes all the same."
    fix: "In D2 of _lym/discussion/decision-record.md, state that the tackler call (sheddriver.TacklerCall) also renders its prompt before it writes the attempt record, so a render failure leaves no attempt and spends no spawn; its prompt inputs need only the attempt directory's paths, not the record. In the D2 acceptance bullet add a tier0 test in internal/sheddriver: a tackler call whose render fails leaves no attempt record, and the next call at the same stop key spawns a fresh tackler with the full budget. It fails on the merge base, where the record is written first."
  - id: F9
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:278
    summary: "Outsider text still reaches a triaged note, because D13 rebuilds provenance later from issue numbers. (1) The guard only requires that a new note record some listed issue. An agent steered by an outsider's issue can file its text under a token-authored listed number, in an upsert body or in the free title and brief of intake import (internal/boardcli/intake.go:26-30), so line 278 is false. (2) D13 reads authors from GitHub at triage time, so a comment carried into a note and then deleted by its author leaves no outsider to find. (3) D14's promote test accepts an issue a line named for a merged note even when that line left it for the operator, and D13 line 243 re-lists nothing after such a merge."
    fix: "In D13 and D15 of _lym/discussion/decision-record.md, have code mark provenance when the text is written (a board-module field). An import by any caller marks the entry when the issue or a carried comment has an author other than the token's login, or the author does not read. Every intake-strand write of text is marked once anything the agent was given has such an author: lym board intake list from that strand prints only the recorded listing and records that fact in the intake record. A merge carries the mark. D13 lists a marked note as left for the operator, besides its live author check, and lists a note again when it gains the mark. D14 promotes no marked note and merges none left for the operator into one it promotes. State that a per-issue author read that fails leaves the note owed. Rewrite line 278's claim. Add D13 and D15 acceptance rows: a note filed under a token-authored number by an agent whose listing holds an outsider's issue is left; so is a note whose outsider comment was deleted after import, and a note merged with a left one."
  - id: F10
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:279
    summary: "D15 names refusals for upsert, merge, promote, release, creation and intake only. From the intake strand, lym board remove, set-status, set-deps, rename and prune stay open: their one role check in the write path is task creation (internal/boardengine/board.go:191). An outsider's issue text can so steer an agent started with no operator step into removing an unheld task or note, or marking it done. A fold into a project is open too (foldIssue checks no kind, internal/boardengine/intake.go:278-310), and a beam's Record-Write renders its project record, which binds member runs, from that body. Line 288's claim that code refuses each steerable write is false."
    fix: "In D15 of _lym/discussion/decision-record.md, state the guard as an allowlist over the write's net change, judged where checkTaskCreation is (internal/boardengine/board.go:191): from the intake role's strand only the two upsert forms and an allowed intake import change the board, and every other change is refused whatever verb made it. Name that writes through writePushed (board.go:274) skip that point and need the same refusal where a verb reaches them. Add that into naming a project is refused like into naming a task. State the bound that the guard trusts the strand name (internal/boardengine/doc.go:281). Add D15 acceptance rows: remove, set-status, set-deps and a fold into a project are refused from the intake strand."
  - id: F11
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:161
    summary: "A chase mutes the slow kinds for the rest of the row, long after its stall ended. A row such as Webster lasts hours. One answered question or one finished long gate hold chased there leaves the key covering every later D6 and D8 stall, so a writer that then sits idle for good is never chased; only the idle notice goes, which D6's rationale says asks no action. That is the entry's own ahead-await-merge incident, and the silent stall the Goal forbids. Line 316 says a severe chase covers while its stall stands, which this line contradicts."
    fix: "In D9 of _lym/discussion/decision-record.md (lines 157-165), state that every cover, severe or slow, lasts only while the covering stall stands: once it ends, a slow stall that still stands or opens later at that key is chased on its own kind's interval and still never posted. Drop the slow-only cover of line 161 and the clause of line 160 that a covered slow stall stays covered, and align line 165. Replace the acceptance row 'a D4 stall that ends, followed by a stall of a slow kind at the same key, which is not chased' with one where it is chased, and add: a question chased and answered at a row, then an idle stall at that row, which is chased."
  - id: F12
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:166
    summary: "A pause can silence a severe stall nobody was told of. A stall chased before a pause stays held after the lift and gets no further chase or post (internal/dobbyengine/severe.go:299-307). If its condition goes on, it still stands, so by line 158 it still covers: an agent question recorded as covered under it is never chased, and under full never posted, for as long as the held stall lasts."
    fix: "In D9 of _lym/discussion/decision-record.md (lines 158-167), state that a stall a pause holds after its chase covers nothing once the pause lifts: each stall it covered that still stands and was never chased is chased beam.halt_chase_min after the lift, as liftStall treats an unchased stall, and under full is posted one interval after that chase. Add an acceptance row: a D7 chase at a row, a question covered under it, a pause and its lift with the gate hold still standing, after which the question is chased and, under full, posted."
---

### [BLOCKING] A batten run's own halt is outside every chase

**Location:** `_lym/discussion/decision-record.md:100`

**Issue:** The chase and the severe post run only for a run whose batten status is `running`, and read only the task pair's halt.
A run halted at a batten row gets the driver's one notice and nothing after it.
D4 and D5 do not say they widen that set.

### [BLOCKING] The tackler's hand-over leaves the attempt that defeats it

**Location:** `_lym/discussion/decision-record.md:345`

**Issue:** D3 covers the tackler's newer-copy refusal, but the tackler records its attempt before it renders.
The successor driver reuses that empty attempt and hands back without judging the stop.

### [BLOCKING] Outsider text can still be triaged as the token's own

**Location:** `_lym/discussion/decision-record.md:278`

**Issue:** A recorded issue number does not say where a note's text came from.
The agent chooses the number, a comment's author can delete it after the import, and a merge folds a left note into a triaged one.

### [BLOCKING] The intake strand can still remove and re-status entries

**Location:** `_lym/discussion/decision-record.md:279`

**Issue:** The guard is described by the verbs it refuses, and destructive board verbs are not among them.
A fold into a project is not refused either.

### [BLOCKING] An ended chase keeps muting idle and overrun stalls

**Location:** `_lym/discussion/decision-record.md:161`

**Issue:** The key of a finished severe stall goes on covering the slow kinds until the row moves, which a stalled row never does.

### [BLOCKING] A held covering stall silences the stalls under it

**Location:** `_lym/discussion/decision-record.md:166`

**Issue:** The cover rule and the existing pause rule together leave a covered, never-mentioned stall unchased after the lift.

## Rejected

Seen and not raised: an incremental round takes new findings at BLOCKING on changed hunks only, and I rated none of these so.
They rest on reading code and text; I ran no test.

- D4's grace: the arbiter spawns under the Go driver's lock, so the lock condition already covers a live driver's gap
  between spawn and strand record.
  The grace acts only after that driver dies, or for a caller holding no driver lock.
  It delays a chase by one minute and F6's fix stands.
- A `driver: llm` run holds no Go driver lock and stamps no halt facts, so D5 would chase its halts while its driver
  works them. The record does not mention that driver kind.
- An interactive Discussion (`loom.discussion.interactive`) or drift judge (`drift.judge_interactive`) is no declared
  wait, so D6 and D8 would have the orch hold a run in an operator interview.
- D9 gives a gate stall the action the gate-hold notice names, but `gateHoldLine` names none.
  The chase that replaces the notice is also not said to carry its process tree, which the orch needs to decide what to end.
- D7's one line per hold fails after a pause lifts or a failed send, where the notice has gone and the chase follows.
- D3 hands back "as today", with the escalation class, on an unreadable on-disk build;
  D5 and its acceptance row say that hand-back is unstamped.
- D13 mails the prime's orch bug notes under beams, while `contracts/orchrole/orch-role.md` has that orch release only
  entries whose `parent_beam` is `root`.
- D10 lets the operator run `lym board intake start`, but the record then names no orch for the questions and D12's line.
- A machine that takes the prime back still holds its old dobby state record, so its seen set is stale rather than absent.
