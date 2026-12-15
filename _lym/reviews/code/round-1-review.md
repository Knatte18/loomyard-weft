---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/watcher_replies.go#settleDeferRefusal
    summary: "A withdraw of the unread refusal that took effect but whose answer or following save was lost keeps the note gate shut until the handoff timeout, so a cycle with its note written is lost."
    fix: "Let the watcher tell a withdrawn refusal from one being read. (1) In internal/orchengine/creel.go add to the Creel interface a method `MailWithdrawn(id int64) (bool, error)`, documented as reporting whether the watcher's mail id was removed unread by a withdraw. (2) In internal/orchcli/creelseam.go implement it on creelSeam by reading `s.client.Log(creelengine.LogFilter{ID: id})` and answering true when an entry with that ID has the event `undelivered` (add a constant `eventUndelivered` beside the file's other event constants, since creelengine's own is unexported) and the reason `creelengine.WithdrawnReason` (exported). (3) In settleDeferRefusal, when the Withdraw answer does not list st.RequestID, call MailWithdrawn(st.RequestID), record an error through creelFailed and answer false as the sibling calls do, and count a true answer as removed. Save the resume-line flag before that call can return early, so a resume line the withdraw removed is not forgotten. (4) Implement the method on the two orchengine.Creel fakes, internal/orchengine/fakecreel_test.go (answer withdrawnPosts[id]) and internal/orchcli/fakecreel_test.go (answer false); scriptedCreel embeds the latter. (5) Correct the doc sentence `One that could not be withdrawn is being read` to match. (6) Cover it as a row in the existing tests, not as new top-level tests: in TestWatcher_DeferRefusalAndNoteGate a withdraw that removes the post and then answers an error, followed by a tick that must reach the next phase, which needs the fake to script an error after the effect; and in TestCreelSeam_FoldsTheJournal the withdrawn fold."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/watcher.go#tickHandoff
    summary: "When the note phase aborts on a question or on the handoff timeout, an unread refusal stays in the orch's mail and later tells it that an ended cycle is still waiting for its note."
    fix: "In tickHandoff, before the two early toIdle returns (`session asked a question during the handoff` and `handoff timed out`), withdraw an outstanding refusal when st.DeferRefusal is DeferRefusalSent, st.RequestID is not zero and creel answers the mail unread. Move the withdraw part of settleDeferRefusal in internal/orchengine/watcher_replies.go into one helper that both callers use, so the abort also sets ResumeLineWithdrawn and clears the pause mark when the receiver-wide withdraw removed the resume line. A failed creel call is recorded through creelFailed and ends the tick with the phase kept, so the next tick retries the abort: w.seen.ask stays set and the timeout is evaluated again. A refusal the withdraw could not remove because it is being read does not hold the abort. Keep the new code out of watcher.go where possible: the file is in the length ratchet at 1153 lines and may only shrink, so move at least as many lines out as the calls add, and lower the entry in cmd/lym/filelength_test.go if the count falls. Cover both aborts as rows of TestWatcher_DeferRefusalAndNoteGate in internal/orchengine/watcher_replies_test.go, with unreadPosts set, asserting phase idle and the refusal's id in withdrawnPosts."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/watcher_replies.go#settleDeferRefusal
    summary: "State.ResumeLineWithdrawn can stay set on disk after its pause mark was cleared, or its clear can go unretried, when the withdraw removed the resume line but not the refusal."
    fix: "In settleDeferRefusal, (1) after clearWithdrawnResumeLine succeeds on the path that answers false, save the state, since clearWithdrawnResumeLine (internal/orchengine/watcher_compact.go) unsets the flag in memory only; and (2) on the branch where the refusal has been read, call clearWithdrawnResumeLine before returning the turn-end comparison, and save when it unset the flag, so a clear that failed on an earlier tick is retried. Saving only when the flag changed keeps the other ticks free of writes. No new test is needed."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchengine/watcher_replies.go#settleDeferRefusal
    summary: "The doc comment, a test comment and the change description justify the turn-end comparison with a turn end that hands the mail out, but the Stop hook records no turn end in that case."
    fix: "Claude's Stop hook command exits before it appends to the events file when it hands mail out (creelStopHookCommand and creelStopDelivery in internal/shuttleengine/claudeengine/settings.go), so name the real case: a turn end recorded before the orch read the refusal, as when the mail wakes an idle orch, must not pass the gate while the note is being written in the new turn. (1) In the settleDeferRefusal doc comment replace the sentence `A turn end that hands the mail out and continues the turn carries the second of the read, and so never counts.` with one saying that a turn end recorded before the read, in the same second included, never counts. (2) In internal/orchengine/watcher_replies_test.go reword the comment above the `defer turn` event, which says the turn end that handed the refusal out continues the turn, to describe a turn end recorded just before the refusal was read; the event and the assertions stay. (3) In _lym/landing/summary.md, in the `Note gate` bullet, replace the sentence `A turn end that handed the mail out and continued the turn so never lets a half-written note through.` with the same real case."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/orchengine/watcher_replies_test.go#assertRefusals
    summary: "assertRefusals asserts the literal `defer` was refused, which is static prose of the new stencil, so a rewording of the stencil fails the watcher tests."
    fix: "In assertRefusals drop the \"`defer` was refused\" entry from the wanted strings and keep the two values Go fills in, the note path and the note template path. To keep telling a refusal from a repeated note request, assert instead that each body in bodies[1:] differs from bodies[0], the note request. Adjust the helper's doc comment, which says each refusal must name the refused answer. Unverified: that the changed helper still fails when the code posts the note request again instead of the refusal; check it by making postDeferRefusal render the note request once and seeing the test fail."
---

The diff makes the change the board entry asks for.
A refused `defer` reaches the orch as mail in both hard and requested cycles, and the gate waits for a turn end after the orch read it.
An unread refusal is withdrawn before `/clear` or `/compact`.
The findings are failure paths around that withdraw, one wrong explanation and one prose assertion.

Verdicts on the focus entries:

- **Refused defer per cycle kind:** correct for hard and requested cycles.
  A soft `defer` behaves as before, and a `defer` after the note is written is still ignored.
- **Note gate and the following step:** correct on the normal paths, and the step runs once.
  F1 is a path that loses the cycle, and F2 a path that leaves stale mail.
- **Stencil and role text:** they match the watcher, apart from F2's ended cycle.
  The stencil is embedded, registered and rendered like its siblings.
- **Tests:** they drive the refused path and the note-phase interplay in both modes.
  The edited test in `watcher_test.go` still checks what its name says, and no assertion was loosened.
- **File split:** the moved code changed only where the refusal needs it.
  The ratchet entry went down from 1213 to 1153, the file's line count, so the limit was tightened.

`lym gate test ./internal/orchengine ./contracts/stencils ./internal/orchcli` passed at tier0: 933 passed, 0 failed, 21 skipped.
F1 to F4 come from reading the code, and no test reproduces them.

### [MEDIUM] A lost withdraw answer holds the gate until the cycle times out

**Location:** `internal/orchengine/watcher_replies.go#settleDeferRefusal`

**Issue:** Creel journals a withdrawn mail as `undelivered`, and a later withdraw does not list it again.
If the connection drops after that, or the watcher dies or its save fails before the result is stored, the state still says `sent`.
On every later tick `MailReadAt` answers zero, because it folds only `read` entries, and `Withdraw` answers without the id.
`removed` is then false each time, and the phase ends with `handoff timed out` although the note is written.
The function's comment says a refusal that could not be withdrawn is being read, which is untrue here.
The change description says a failed withdraw holds the gate until a later poll succeeds, which also does not hold here.
The existing test scripts a withdraw that fails before any effect, so it does not reach this case.

### [MEDIUM] An aborted note phase leaves a stale refusal in the orch's mail

**Location:** `internal/orchengine/watcher.go#tickHandoff`

**Issue:** Both early aborts call `toIdle`, which clears the request id and the refusal's standing and releases the hold, but withdraws nothing.
The timeout counts from the read of the first note request, so it can expire while the refusal is still unread, for example during one long tool call.
A question asked before the next delivery reaches the same state.
The orch then reads that the cycle "is still waiting for your orch note" and writes a note nothing consumes.
Before this diff a timeout could not leave unread cycle mail, since it needed the only mail to be read first.
Two lenses, code-correctness and code-affected-set, found this independently.

### [LOW] The withdrawn resume line's flag is not always saved or retried

**Location:** `internal/orchengine/watcher_replies.go#settleDeferRefusal`

**Issue:** The receiver-wide withdraw can remove a lifted pause's resume line while the refusal itself is being read.
The state is saved with `ResumeLineWithdrawn` set, and `clearWithdrawnResumeLine` then unsets it in memory only.
The function answers false, so nothing saves the change, and a later clear can unmark a line that was posted again.
If that clear fails instead, the next tick may find the refusal read and return without retrying it.

### [LOW] The reason given for the turn-end comparison is wrong

**Location:** `internal/orchengine/watcher_replies.go#settleDeferRefusal`

**Issue:** The comment says a turn end that hands the mail out carries the second of the read.
The Stop hook writes no turn-end event when it hands mail out, so that event never exists.
The comparison is still needed, because a turn end recorded before an idle orch was woken by the refusal would otherwise pass the gate in the middle of the new turn.
The same wrong reason stands in the test comment and the change description.

### [LOW] A test asserts the stencil's static prose

**Location:** `internal/orchengine/watcher_replies_test.go#assertRefusals`

**Issue:** The helper requires the text "`defer` was refused" in each refusal body.
That text is fixed wording of `orch-template-defer-refused.md`, and the rubric's test economy rule names such an assertion as a finding.

## Rejected

- `enter` and the cycle start in `tickIdle` do not reset `DeferRefusal` beside its sibling fields (handler): `toIdle` and `ResetForFreshLaunch` reset it, and nothing reads it outside the note phase.
- A second `defer` to the original note request after a refusal was posted is dropped without its own refusal (handler): the orch already has a refusal in its mail, so it is not left uninformed.
- The `two-way` door call in the change description (handler): the new `defer_refusal` state key is additive, the state is rewritten through `internal/state`, and a file without the key decodes as none.
