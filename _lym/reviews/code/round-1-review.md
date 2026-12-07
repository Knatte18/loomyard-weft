---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/overview.md:2400
    summary: The new settlement-table row nudge-await is missing from the overview's rendered autonomy table, which breaks PATTERN-autonomy-table and fails TestOverviewAutonomyTable_MatchesTheRenderer.
    fix: "In docs/overview.md, inside the autonomy table markers, insert the line `| nudge the agent holding an idle or overrun row through creel and read its reply, before a piecer or the orch takes the stall | none | none | lym |` directly after the row `| re-run a landing halted on transient failures only | none | none | lym |` (line 2400) and before the row `| start a cold piecer for a run notice or a chase in place of the orch's wake; ... |`. This follows the order in stopclass's actionOrder. Then run `lym gate test ./internal/orchengine` and confirm TestOverviewAutonomyTable_MatchesTheRenderer passes."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/nudge.go#carryNudge
    summary: The agent reading or answering the nudge is itself agent activity, so the nudged idle stall (or an unchased overrun stall, through atWorkRuns) reads gone and carryNudge records a lym-settle although the run never left its row visit. The later outcome line then claims the run moved and the agent had not replied.
    fix: "In carryNudge (internal/dobbyengine/nudge.go), stop treating the nudged stall's absence as its end. Set EndedAt and call recordNudgeSettle only when the child is still running at a different row visit (child.State == childStateRunning && stallPlace(child) != nudge.Place), and only while EndedAt and HandedAt are zero. When the child leaves the running state, as at a halt, drop the nudge with no settle event. While the child stays at nudge.Place, keep the nudge unchanged whether or not nudge.Stall is among this tick's stalls, so a slow stall that returns at the same visit reaches nudgeFirst with the nudge still pending. nudgeFirst then reads the reply and hands on once nudgeReplyWait has passed. The `stands` check goes. This one change also fixes three other cases. An idle and overrun pair at one visit can no longer settle falsely. A runNotices state-read failure, which empties quietRuns and unreadQuiet, no longer settles. The reply is no longer skipped once EndedAt is set. EndedAt can now only be set on a row change, which drops the nudge, so remove the `!nudge.EndedAt.IsZero()` cases from nudgeOutcome: \", which had not replied when its stall ended\" and \"; the run moved after the nudge and stalled again at the same row\". Then remove the EndedAt field from NudgeState and sameNudge, and update the doc comments of carryNudge, NudgeState, the dobbyengine doc.go nudge section and the docs/overview.md paragraph to say a settle is recorded when the run leaves the row visit after the nudge. In TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall (internal/dobbyengine/piecer_test.go), change the `moves` row so that fresh activity alone records no settle and still hands on with the reply line. Add the settle case as a row in which the fake child's history length grows after the nudge, and assert the one batched settle there. The fake child reading that the harness exposes for HistoryLen is unverified: I did not read newKnockOffHarness."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/nudge.go#nudgeTakesStall
    summary: The board entry's case, a piecer that nudges an agent and then reads lym creel log for the reply, still holds for every stop the dobby does not nudge first. That covers the quiet run notice, which the change description defers to a follow-up note, and driver, arbiter, gate, verify and unsettled stalls. No Added after Discussion entry narrows the scope that way.
    fix: "The run's parent rules on one of two choices. (a) Accept the narrowing to idle and row-overrun chases, with quiet-notice-before-nudge as a follow-up board note. (b) Widen the step: either have the piecer's `nudge` verb (internal/dobbyengine/piecer.go, the piecerVerbs entry for ActionPiecerNudge) post through lym and wait a bound for the reply, printing it to the piecer, or bring the quiet run notice under nudgeFirst before offerPiecer in runNotice (internal/dobbyengine/runnotice.go). The fixer leaves the code as it stands until the parent rules."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/nudge.go:447
    summary: The nudge's ten-minute wait counts paused intervals as awake time. A pause during the wait spends it, and after the lift the stall hands on saying the agent gave no reply within 10 minutes, though it was paused the whole time.
    fix: "Pass the run's paused intervals to the wait clock as the stall and row clocks do. Add a `paused []pauserecord.Interval` parameter to nudgeFirst and to chaseStall, which already passes `sleeps`, and compute `pauserecord.AwakeSince(nudge.At, now, sleeps, paused)`. In knockOffRun, pass `pause.Intervals` (already read at the top of knockOffRun) through the chaseStall call."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/nudge.go:419
    summary: When a run's level drops from full while a nudge stands, nudgeFirst returns at the level check before the recorded nudge is read, so the orch's chase line leaves out that the agent was already nudged and what came of it.
    fix: "In nudgeFirst, check `nudge.ID != 0` before the level check. A recorded nudge, at any level, sets HandedAt if it is zero and returns `false, nudgeOutcome(*nudge)`, so the line carries the outcome. Keep the level, kind and seam checks only on the path that sends a new nudge (`nudge.ID == 0`)."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:135
    summary: The orch role's list of dobby line kinds does not name the new `[dobby nudge]` line that recordNudgeSettle sends to the orch when a settle is not batched, so the orch gets a line its role does not describe.
    fix: "In contracts/orchrole/orch-role.md, in the list of dobby line kinds (around lines 131-141), add a bullet worded like its siblings: a line opening `[dobby nudge]` reports a stall that ended after the dobby's own nudge of the agent holding the row. lym settled it, and it asks for nothing."
---

The decision record holds only the board entry, with no `Added after Discussion` entries, so the amended entry is the measuring stick.
The review range is the single commit `5c2119d36` over `de2e1585c`.

### [BLOCKING] The overview's rendered autonomy table lacks the nudge-await row

**Location:** `docs/overview.md:2400`
**Issue:** `ActionNudgeAwait` is added to `internal/stopclass/actions.go` and `actionOrder`, but the overview's rendered table between its markers is unchanged.
`PATTERN-autonomy-table` requires the overview's block to be rendered from the table.
`lym gate test ./internal/orchengine`, run in this review, fails `TestOverviewAutonomyTable_MatchesTheRenderer` at `internal/orchengine/autonomytable_test.go:77`.

### [BLOCKING] The nudge's own reply ends the stall it waits on, recording a false lym-settle

**Location:** `internal/dobbyengine/nudge.go#carryNudge`
**Issue:** `readRunningStalls` keys an idle stall on `idleSince`, so any fresh agent activity removes it.
An unchased overrun stall is also dropped while `atWorkRuns` holds, which a mid-turn session sets.
Reading or answering the nudge is that activity.
`carryNudge` then reads the stall gone (`!stands`) while the child is still at the same row visit, sets `EndedAt` and records a `lym-settle` event.
The change description says "A reply alone does not end it, since the run has to move", and the code does the opposite.
Once `EndedAt` is set, `nudgeFirst` never reads the reply again.
The next stall at the same visit is then handed on with "which had not replied when its stall ended; the run moved after the nudge", which is false on both counts.
The same check settles falsely in three more cases:
- with an idle and an overrun stall at one visit, when only the nudged one ends;
- on a tick where `runNotices` fails its state read and leaves `quietRuns` empty;
- when the child halts.

### [MEDIUM] The piecer's own nudge-then-read path stays for every stop the dobby does not nudge

**Location:** `internal/dobbyengine/nudge.go#nudgeTakesStall`
**Issue:** The entry's "What was seen" names a piecer that nudges through `lym creel post` and reads `lym creel log`.
The diff puts a dobby nudge ahead of idle and row-overrun chases only.
The piecer's `nudge` verb, and its stencil's pointer to `lym creel log`, remain for the quiet run notice and the other stall kinds.
The change description files the quiet notice as a follow-up, which is a narrowing the record does not carry.
Whether that narrowing stands is the parent's call.

### [LOW] Paused time spends the nudge's wait

**Location:** `internal/dobbyengine/nudge.go:447`
**Issue:** `pauserecord.AwakeSince(nudge.At, now, sleeps)` leaves paused intervals in, while the row clock in `readRunningStalls` leaves them out.
`holdKnockOffs` keeps the nudge over a pause, so the wait runs out during it.

### [LOW] A level change drops the recorded nudge's outcome from the chase line

**Location:** `internal/dobbyengine/nudge.go:419`
**Issue:** The level check comes before the recorded-nudge branch.
After a drop from `full`, the orch's chase line no longer says the agent was asked.

### [LOW] The orch role does not list the `[dobby nudge]` line

**Location:** `contracts/orchrole/orch-role.md:135`
**Issue:** `recordNudgeSettle` sends `[dobby nudge] <slug>: ...` to the orch when the settle is not batched.
The role's list of dobby lines has no entry for it, and `role-chases.md` loads only on `[dobby chase]`.

## Rejected

- The code-scope lens's LOW, that the reply's text is not judged in Go: the entry asks lym to read and judge the reply, and the diff judges it by whether the run moves, which the change description states as a design decision. Classifying free text in Go would be a new judgement the entry does not ask for, and the quoted reply goes to the piecer or orch that takes the stall.
- The code-correctness lens's F2 (idle and overrun pair), F3 (state read failure) and F4 (halt settles): each is the same defect as the BLOCKING settle finding, and its fix closes them, so they are folded into it.
- No finding is raised on `ReplyOutcome`'s wait. A timed-out peek closes its connection, and the daemon's `awaitOutcome` cancels the waiter through its close watch. A reply to the dobby's program name stays unread mail under that name. It carries no fallback, so creel's fallback move never sends it to a strand.
