---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: decision
    location: internal/shuttleengine/send.go:810
    summary: A command seen queued confirms with nil when the window closes, before it runs, and CompactedSince is not read; the Goal's Idea asks for a wait until it runs. The record's ruling arbiter-r1-c3c9ea accepts this, but no added entry is listed, so the format keeps the held finding open.
    fix: "Defer to the run's parent. The two choices: accept the nil confirmation as ruling arbiter-r1-c3c9ea already does (the turn it waits behind can outlast any submit window; the compact's own session start inside the window and the retry check back it up), recording it as an added entry so this finding resolves; or build a wait in confirmPasted in internal/shuttleengine/send.go that holds a queued send until a turn end past sentAt and then reads Runner.CompactedSince for a compact, with a bound no record sets today."
  - id: F2
    carries: F3
    severity: LOW
    class: decision
    location: internal/shuttleengine/send.go#retryLanded
    summary: When the queued reading misses, a queued compact fails as taken for a prompt, and a creel retry that reads the session idle after the turn's Stop but before the compact's SessionStart line types the compact again. Ruling arbiter-r1-adf42d accepts the gap; no added entry is listed, so it stays open.
    fix: "Defer to the run's parent. The two choices: accept the gap as ruling arbiter-r1-adf42d does, since it needs the queued reading (now tied to the command's own message line in Claude.QueuedInput, internal/shuttleengine/claudeengine/session.go) to miss first, recording it as an added entry; or build a hold in retryLanded that returns ErrSessionBusy while a turn end lies past the record's offset with no session start of the landing source after it, under a new bound setting no record names. Unverified: whether the readiness reading takes the pane as ready during a compaction; no live pane was read."
  - id: F3
    carries: F7
    severity: LOW
    class: decision
    location: internal/shuttleengine/send.go#retryLanded
    summary: retryLanded takes any session start of the landing source past the record's offset, an auto-compact or an operator's own clear or compact included, as the command's own effect, so the retry types nothing. Ruling arbiter-r1-740799 accepts this; no added entry is listed, so it stays open.
    fix: "Defer to the run's parent. The two choices: accept it as ruling arbiter-r1-740799 does, since a session of that source restarted anyway and the next send clears the record, recording it as an added entry; or build a tie between pendingSend (internal/shuttleengine/rundir.go) and the command's own session start, which no signal the code reads carries today: pendingSend holds Text and EventsOffset only, and a session-start signal carries its source but not its cause."
  - id: F4
    carries: F8
    severity: LOW
    class: decision
    location: internal/shuttleengine/send.go:742
    summary: Reload-plugins and remote-control pass no landing source, so a resend of one whose queued reading missed is typed again without checking whether the earlier one ran. Ruling arbiter-r1-e217a5 accepts this gap; no added entry is listed, so it stays open.
    fix: "Defer to the run's parent. The two choices: accept the gap as ruling arbiter-r1-e217a5 does, recording it as an added entry; or build a reading for remote-control from its connection record (remoteControlCheckpoint and awaitRemoteControl in internal/shuttleengine/session.go) so retryLanded types nothing once a connection is recorded past the earlier paste. Reload-plugins has no signal to read."
prior:
  - id: F1
    status: resolved
    answer: Claude.QueuedInput now takes the command and reads queued only when the hint's own line opens under a caret message line that starts with the command's name; the layout matches the live incident capture in _bolt/.lym/creel/daemon.log line 4623, and TestQueuedInput covers another queued message and a quoted hint.
  - id: F2
    status: open
    answer: No added entry is listed; ruling arbiter-r1-c3c9ea accepts the behaviour, but the format resolves a held finding only on an added entry's title.
  - id: F3
    status: open
    answer: No added entry is listed; ruling arbiter-r1-adf42d accepts the gap.
  - id: F4
    status: resolved
    answer: The PATTERN-reed-panes.md bullet now names the prompt-taken command as a writer and states both retry conditions, matching pasteVerified and retryLanded.
  - id: F5
    status: resolved
    answer: The pendingSend doc names the prompt-taken command and the landing-source session start.
  - id: F6
    status: resolved
    answer: The typeVerified doc line names the prompt-taken record and says its retry types nothing once seen to take effect, which holds for every branch of retryLanded.
  - id: F7
    status: open
    answer: No added entry is listed; ruling arbiter-r1-740799 accepts it.
  - id: F8
    status: open
    answer: No added entry is listed; ruling arbiter-r1-e217a5 accepts the gap.
  - id: F9
    status: resolved
    answer: confirmPasted skips the draft and foreign-text failures once queued and returns nil at window close when queued; the new checkPastedSessionCommand row with operator text after a queued command pins it.
---

Review range: `git diff 91921b36553e4fdb989c5c945c8a77390a91effb..HEAD`, read through the per-package diff pieces, with the range's commit messages.
`lym gate test ./internal/shuttleengine/claudeengine ./internal/shuttleengine` passed at tier0 (3004 passed, 0 failed).

No new BLOCKING finding on a changed hunk.
The four open findings are the held `decision` findings of round 1, carried at LOW.

Conflict between instructions, stated rather than picked silently:
the rubric says a finding a `## Rulings` entry settles is not raised again,
and the record holds rulings accepting F2, F3, F7 and F8.
The review format allows a held `decision` finding to resolve only by quoting the title of a listed added entry, and none is listed.
I followed the format and carried them, lowered to LOW, each naming its ruling, so the parent can close them by recording the rulings as added entries.

### [LOW] A queued command confirms before it runs, without CompactedSince

**Location:** `internal/shuttleengine/send.go:810`
**Issue:** Carries round-1 F2. Held by the parent; ruling arbiter-r1-c3c9ea accepts it, and the change description states why CompactedSince is not used. Kept open only because no added entry is listed.

### [LOW] A retry between the turn's Stop and the compact's session start types the compact again

**Location:** `internal/shuttleengine/send.go#retryLanded`
**Issue:** Carries round-1 F3. Ruling arbiter-r1-adf42d accepts the gap. Kept open only because no added entry is listed.

### [LOW] Any session start of the landing source satisfies the retry check

**Location:** `internal/shuttleengine/send.go#retryLanded`
**Issue:** Carries round-1 F7. Ruling arbiter-r1-740799 accepts it. Kept open only because no added entry is listed.

### [LOW] Reload-plugins and remote-control resends do not check the earlier effect

**Location:** `internal/shuttleengine/send.go:742`
**Issue:** Carries round-1 F8. Ruling arbiter-r1-e217a5 accepts it. Kept open only because no added entry is listed.

## Focus verdicts

1. Queued reading tied to the command.
   `commandQueued` passes the send's text to `Claude.QueuedInput`, which takes the command's first word and requires the `⎿ Queued · ctrl+x ctrl+s to send now` line to open, after whitespace removal, under a `❯` line starting with that name; each later `❯` line resets the tie.
   The live capture of the incident has exactly this layout, NBSP after the box caret included, which `normalizeCapture` strips.
   A command taken as a prompt shows its message with no hint under it, so it does not read as queued; another queued message and a transcript line quoting the hint read false (rows in `TestQueuedInput`).
   Residual bounds, no defect at this round's severity bar: a transcript quoting both lines, which the doc states; and only the name is compared, so an operator's own queued `/compact` with other arguments reads as this send's, in which case a compact still runs.
   The reading is taken once, at the first instructionless turn start, which is the moment the pane shows the queued message.
2. `confirmPasted` once queued: window close returns nil; a box holding other text passes through the `queued` case with no failure; a box still holding exactly the command gets a guarded Enter; an unreadable box ends in nil at close.
   This departs from the Idea's wait-until-run, and ruling arbiter-r1-c3c9ea accepts the departure; the change description states it. Carried as F1 above.
3. `retryLanded` with a landing source: a retry after the Stop and before the session-start line finds none past the offset and types the command again (ruled, carried as F2); a session start of that source from another cause makes the retry type nothing (ruled, carried as F3).
4. Pending-send descriptions: `pasteVerified` is the only writer (`savePendingSend` has one caller), on draft, not-landed and prompt-taken failures.
   `PATTERN-reed-panes.md`, the `pendingSend` doc and the `typeVerified` doc each name that set and the two retry conditions, a turn start for a text that starts a turn and a session start of the landing source for a command with one; they agree with the code.
