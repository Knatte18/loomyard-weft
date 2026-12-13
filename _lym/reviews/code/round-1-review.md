---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/sendsignals.go#commandQueued
    summary: A command really taken as a prompt reads as queued whenever the capture shows the queued hint for any other input or a transcript line quoting it. The send then returns nil and keeps no pending record, and creel settles the inject as injected, so the clear or compact silently never runs.
    fix: "Tie the queued reading to this command. Change QueuedInputReader.QueuedInput to take the command text as well (QueuedInput(capture, command string) bool in internal/shuttleengine/engine.go). In claudeengine/session.go, read it as queued only when the normalized command text appears directly before the queued hint in normalizeCapture's output, i.e. strings.Contains(normalized, normalizeCapture(command)+queuedInputNeedle) or the command's line sits on the line right above the hint line. Pass text from commandQueued in sendsignals.go. Update the fake slashPasteEngine.QueuedInput in session_test.go to match, and add a row to TestQueuedInput where a transcript line quotes the hint above an idle box and reads false. Unverified: that Claude Code draws the queued text right above its hint. The TestQueuedInput fixture assumes this layout, and no live capture was read to confirm it."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/send.go:774
    summary: "The Goal's Idea asks that a queued command be waited for until it runs, read through CompactedSince for a compact. confirmPasted instead returns nil once the window closes (or at once without a landing source), and CompactedSince is not used. Only the change description gives a reason (summary.md: CompactedSince needs a turn end's transcript); no ruling licenses it."
    fix: "Defer to the run's parent. The two choices: accept that a queued command confirms with nil before it runs, since the turn it waits behind can outlast any submit window and the compact's own session start or the retry check backs it up; or build a wait that holds the send until a turn end past sentAt and then reads CompactedSince (Runner.CompactedSince in session.go) for a compact, with a bound the record does not set."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/send.go#retryLanded
    summary: "When the single capture misses the queued hint, a queued compact still fails as taken for a prompt. The provider runs it once the turn ends. A creel retry that reads the session idle after that turn's Stop, but before the compact's SessionStart line is written, finds no session start and types the compact again. That is the Goal's case of a retry arriving while the command runs."
    fix: "Defer to the run's parent. The two choices: accept the gap, since it needs the queued reading to miss first; or build a hold. One way: retryLanded for a startsNoTurn send with a landing source returns a hold (ErrSessionBusy) while a turn end lies past the record's offset with no session start of the source after it and less than a bound has passed. That bound is a new setting no record names. Unverified: whether sessionReadiness (readiness.go:192) reads ready during a compaction. Its hook state after Stop reads idle, but the pane reading during compaction was not checked against a live pane."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-reed-panes.md:76
    summary: "The pending-send bullet still says a record is kept only by a send that may leave its text in the box. It also says the same text with a turn start past the offset types nothing, and otherwise the send types as usual. After the diff, a command taken as a prompt also records, and a command that starts no turn types nothing on a session start of its landing source past the offset."
    fix: "In pattern/PATTERN-reed-panes.md, rewrite the bullet that opens 'A send that may leave its text in the box records'. It states that such a send, and a command the provider took as a prompt, record {text, events offset} in pending-send.json. It states that the next send of the same text types nothing when, for a text that starts a turn, a turn start lies past the offset, and when, for a command with a landing source (clear, compact), a session start of that source lies past the offset; otherwise the send types as usual."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/rundir.go:301
    summary: The pendingSend type doc still says it records only a send that may have left its text in the box, and that a later turn start past EventsOffset reads as the text going out; it now also records a command taken as a prompt, whose retry reads a session start of its landing source.
    fix: "In internal/shuttleengine/rundir.go, reword the pendingSend doc: it records a send that may have left its text in the strand's input box, or a command the provider took as a prompt; EventsOffset is the events-file size just before the text was written, so a later turn start past it, or for a command a session start of its landing source, reads as the text having taken effect."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/run.go:1732
    summary: The typeVerified doc says a paste that may have left its text in the box is recorded and its retry types nothing when a turn has started since; for a command the record now also follows a prompt-taken failure, and a session start of the landing source, not a turn start, decides the retry.
    fix: "In internal/shuttleengine/run.go, replace the line 'A paste that may have left its text in the box is recorded in the run's pending-send file, and the retry of the same text types nothing when a turn has started since.' with two lines. The first says a paste that may have left its text in the box, or a command taken as a prompt, is recorded in the run's pending-send file. The second says the retry of the same text types nothing when a turn has started since, or, for a command, when a session start of its landing source has."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/send.go#retryLanded
    summary: retryLanded takes any session start of the landing source past the record's offset as the command's own effect, so an auto-compact or an operator's own clear or compact in that span makes the retry of a wanted compact or clear type nothing and report success; the record holds nothing that ties the session start to the paste.
    fix: "Defer to the run's parent. The two choices: accept it, since a session of that source restarted anyway and the record is cleared by the next send to the strand; or build a tie between the record and the command's own session start. No signal the code reads today carries one: pendingSend holds Text and EventsOffset only, and a session start signal carries its source but not the command that caused it."
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/send.go:742
    summary: The Goal asks that a resend of a session command first check whether the earlier one took effect. For reload-plugins and remote-control, retryLanded returns false since they pass no landing source, so one whose queued hint the capture missed fails as taken for a prompt and is typed again. The change description states the gap; no ruling licenses it.
    fix: "Defer to the run's parent. The two choices: accept the gap the change description states, since both write no session start; or build a reading for remote-control from its connection record. TurnOnRemoteControl already reads it through remoteControlCheckpoint and awaitRemoteControl in session.go. The reading would let retryLanded type nothing once the session records a connection past the earlier paste. Reload-plugins has no signal to read."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/send.go:803
    summary: Once a command is seen queued, a box that holds operator text or stays unreadable still ends the send in ErrForeignBoxText or ErrSubmissionNotLanded, so creel journals the inject unconfirmed although the provider holds it and will run it.
    fix: "In confirmPasted in internal/shuttleengine/send.go, when queued is true, return nil instead of failing. At the window close (the windowClosed branch), return nil when submitted or queued. In the switch, skip the ErrSentTextInDraft and ErrForeignBoxText cases when queued is set, since the command has left the box. Add a row to checkPastedSessionCommand with pasteLine START, pane IDLE QUEUED and afterPaste holding operator text, wanting nil. Unverified: that this row fails on the current code before the change."
---

The diff makes the change the Goal asks for where it matters most. A command Claude Code shows queued no longer fails as taken for a prompt, and a retried clear or compact types nothing once its session start is past the earlier paste.
No finding is BLOCKING.
PATTERN-file-length holds, with send.go at 1037 lines and its ratchet entry lowered to that count.
PATTERN-shuttle-provider-seam holds: the hint needle lives in claudeengine, behind an optional capability.
The commit carries a `Root-Cause:` trailer that names the defect the diff removes.
The change description's test claims hold against the old code: the queued row would have failed with ErrCommandTakenAsPrompt, and the pending-record row would have pasted again.

### [MEDIUM] The queued reading is not tied to the command's own text

**Location:** internal/shuttleengine/sendsignals.go#commandQueued

**Issue:** `commandQueued` asks whether the queued hint appears anywhere in one plain capture.
A transcript quoting `Queued · ctrl+x ctrl+s to send now` counts, and so does an operator's own queued message.
An orch session working on this very defect is a realistic source of the first.
In either case a command really taken as a prompt reads as queued.
The sticky `queued` flag then lets the send confirm with nil, and no pending-send record is written.

### [MEDIUM] A queued command is confirmed without waiting for it to run

**Location:** internal/shuttleengine/send.go:774

**Issue:** The Idea says to wait for a queued command to run, reading `CompactedSince` for a compact.
`confirmPasted` instead returns nil when the window closes, or at once for a command without a landing source.
The departure is the writer's own and carries no ruling.

### [MEDIUM] A retry during the queued compaction's run still retypes it

**Location:** internal/shuttleengine/send.go#retryLanded

**Issue:** The retry check reads only a session start past the offset.
In the gap between the turn's Stop and the compact's SessionStart line, a queued compact whose hint the capture missed is typed again, if readiness reads idle in that gap.

### [MEDIUM] PATTERN-reed-panes' pending-send bullet is stale

**Location:** pattern/PATTERN-reed-panes.md:76

**Issue:** The repository's rule document now contradicts the code, both on who writes the record and on what makes a command's retry type nothing.

### [LOW] pendingSend doc is stale

**Location:** internal/shuttleengine/rundir.go:301

**Issue:** The type doc names only the box case and the turn-start reading.

### [LOW] typeVerified doc is stale

**Location:** internal/shuttleengine/run.go:1732

**Issue:** The doc names only the box case and the turn-start reading for the retry.

### [LOW] Any session start of the landing source counts as the command's own

**Location:** internal/shuttleengine/send.go#retryLanded

**Issue:** An auto-compact, or an operator's own clear or compact, past the offset makes the wanted retry type nothing.

### [LOW] Reload-plugins and remote-control resends are unchecked

**Location:** internal/shuttleengine/send.go:742

**Issue:** The Goal's resend check covers every session command, and these two keep their former retry.

### [LOW] A queued command still fails on a foreign or unreadable box

**Location:** internal/shuttleengine/send.go:803

**Issue:** After `queued` is set, the box branches and the window-close branch never look at it, so the inject is journaled unconfirmed.

## Rejected

- Skill load not guarded against running twice: `LoadSkills` sends through `sendVerified` as a prompt (session.go:60), so the unchanged turn-start check in `retryLanded` guards its resend, as the change description says.
- Leftover pending record making a much later identical command type nothing: every later `sendVerified` to the strand clears the record, so that needs no other send between two identical commands. It is the same exposure the record already had for prompts.

## Focus departures

- The fifth directive asks: "settle whether the needle matches what Claude Code actually renders (wrapping, narrow panes, the capture range CapturePane returns)". The settlement was made from the code alone. `normalizeCapture` strips all whitespace, so a hint wrapped at any space or line end still matches. No live Claude Code pane was captured, so a narrow pane that truncates the hint, and the hint's exact rendered wording, stay unverified beyond the wording quoted in the board entry's Seen section.
