---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/testdata/corpus/hook-capture/events.jsonl:1
    summary: "The diff changes how the Claude engine reads hook events but does not record the affected kinds again, which PATTERN-test-stand-ins requires in the same task."
    fix: "Leave the code in place and defer to the run's parent, since the recording needs a tier3 run, which is the operator's call. Choice 1: approve one run of TestSmokeTurnsHookCapture (internal/shuttlecli/smoke_turns_test.go) with LYM_TURN_KEEP_DIR set to a lasting directory. Then promote the kept events.jsonl, call-ends.jsonl and transcript.jsonl into testdata/corpus/hook-capture with ids and paths scrubbed as before, update date, claude_code_version, turn_ends and states in case.yaml, and update the hook-capture row of TestParseSessionSignals in signals_test.go. Choice 2: rule that the old recording stands for this task. Unverified: whether the earlier live run's directory still exists; a search of /tmp and this worktree's .lym for call-ends.jsonl found none. If it exists, it can be promoted without a new run."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/shuttleengine/claudeengine/hookcmd_integration_test.go:571
    summary: "askEndRows adds a shell stub that stands in for the repository's own hook-ask-end verb, which PATTERN-test-stand-ins forbids, and no test runs the verb to a written record."
    fix: "In askEndRows, make the stub a wrapper that records and passes the call on, which the PATTERN entry allows. Get the real binary with lymbin.Build(t) from internal/testkit/lymbin, which tier1 files may use, and pass its path in an environment variable such as REAL_LYM. Have the script write \"$*\" to \"$STUB_ARGV\" and then run exec \"$REAL_LYM\" \"$@\". Remove STUB_STDIN, stdinPath and the test's own call of New().RecordAskEnd, so the state each step asserts comes from the record the real verb wrote. Keep the wantVerb and argument checks. Unverified: whether the built lym needs more environment than the row's PATH, such as HOME, and whether the build moves the package's cost baseline; if it does, raise it with lym gate baseline raise and a reason. Also unverified: that the row still fails when the hook command or the verb is broken; check that once."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/signals.go:191
    summary: "An elicitation dialog is read as a second notice of whatever ask is open, so it is dropped and the session reads busy while the dialog waits; raised alone after the main turn's end, it can outlive its answer."
    fix: "In signalFromPayload's Notification case, give the ask of elicitation_dialog and elicitation_url_dialog a fixed non-empty Call, a named constant such as elicitationCall, so OpenAsks.Apply opens an ask of its own. Keep Call empty for permission_prompt. Read the notification type elicitation_response as a SessionSignalAskEnd with that same Call and the payload's agent_id; the Notification hook already records the line, so no new hook is needed. Extend the Call comment in sessionsignal.go to cover a dialog that belongs to no named call. In TestParseSessionSignals, correct the two elicitation rows and the row that expects elicitation_response to yield nothing. In TestSessionFold, add a row where an elicitation opens beside a call's ask, the call ends, and the state still reads asking until the elicitation ends. Unverified: no Notification payload is captured, so the agent_id on both lines rests on Claude Code's hook reference, whose Notification example carries none."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/askend.go:87
    summary: "A denied or timed-out call beside a long call of the same batch keeps the session asking until the whole batch ends, while the entry asks for release when the call itself ends."
    fix: "Defer to the run's parent. Claude Code's hook reference says PostToolUseFailure does not fire for a permission denial and PermissionDenied fires only for auto mode, so no hook marks the end of one denied call. Choice 1: accept the gap, and say in the Hooks section of claudeengine/doc.go that a denied or timed-out call's ask stands until its batch ends. Choice 2: build another source for the denial, such as the call's tool result in the transcript. Unverified: when Claude Code writes a denied call's result to the transcript while a sibling call still runs. Do not end asks on PreToolUse in either case, since a sibling call can start while the dialog stands."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/sessionstate.go:291
    summary: "An interrupt releases the asking state but leaves its ask in openAsks, so a later ask of a background fork keeps the session asking after that ask has ended."
    fix: "Keep each ask's signal time in openAsk (openasks.go), and match asks in Apply on agent and call alone. Add an OpenAsks method that drops every ask not newer than a given time, with a zero time on either side counting as not newer, as derivedIsAskReleasedBy does. In applyTranscriptMarkers, when facts.Interrupted is true, call it with facts.InterruptAt before the release check, and release the ask also when derivedIsAsk is true and no ask is left open. That covers a fold kept across calls and one that reads every signal at once. Unverified: whether PostToolBatch fires for a batch an interrupt ended, which would end the ask by itself."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/sessionstate.go:213
    summary: "After an ask has ended, an idle notice in the same turn leaves the session reading busy, though the same notice right after a turn start reads as a contradiction."
    fix: "In applySignal's SessionSignalIdleNotice case, also set the unknown, contradiction state when the newest signal is a SessionSignalAskEnd and derivedIsRunningTurn() is true. Leave a restored turn end as it is, which the derivedIsRunningTurn check does."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:282
    summary: "The doc says a session reads as it did before the first ask once all have ended, but the fold restores only a turn end and reads every other earlier state as a running turn."
    fix: "Replace the sentence with one that says the session reads as asking until every open ask has ended, and then as a running turn, or as the turn end the first ask came after."
---

The change does what the board entry asks in the reported case: once the dialog's call has ended, the session reads busy again.
Two findings block it, and both come from `PATTERN-test-stand-ins`.

The claims about Claude Code's hooks below come from its public hook reference (`code.claude.com/docs/en/hooks.md`), read during this round.
No live session was run.

### [BLOCKING] The hook recording was not made again

**Location:** `internal/shuttleengine/claudeengine/testdata/corpus/hook-capture/events.jsonl:1`

**Issue:** `pattern/PATTERN-test-stand-ins.md` says a change to how an engine "reads an event" "records the affected kinds again through those tests in the same task".
This diff reads new fields from `PermissionRequest`, and it reads `PostToolUse`, `PostToolUseFailure` and `PostToolBatch` as ends of asks.
The corpus case still dates from 2026-10-11 and Claude Code 2.1.296, and holds no call end and no denied request.
`_lym/landing/summary.md` says the live test was run once and that the case was not replaced.
No recorded call end therefore reaches the reader in any test below `tier3`.

### [BLOCKING] A shell stub stands in for the repository's own verb

**Location:** `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:571`

**Issue:** The PATTERN entry allows no stand-in for a repository module, and says "No change adds a stand-in this rule forbids".
`askEndRows` writes a `lym` script that only saves its arguments and input, and the test then calls `RecordAskEnd` itself.
The verb in `internal/shuttlecli/hookaskend.go` is skipped.
Its only test, in `hookedit_test.go`, uses an engine that does not exist, so nothing proves that the verb writes a record.

### [MEDIUM] An elicitation dialog is lost beside another ask

**Location:** `internal/shuttleengine/claudeengine/signals.go:191`

**Issue:** `OpenAsks.Apply` ignores an ask with no call while any ask is open.
That is right for `permission_prompt`, which repeats a `PermissionRequest`, but an elicitation is a dialog of its own.
When a fork's permission ask is open, the main agent's elicitation is ignored, and the end of the fork's call makes the session read busy while the elicitation waits.
Before this diff it read asking.
The reverse also happens: the reference's `Notification` example carries no `agent_id`, so the elicitation of a background fork would be kept under the main agent.
The fork's own batch then never ends it, and the session reads asking until the next turn.

### [MEDIUM] A denied call waits for its whole batch

**Location:** `internal/shuttleengine/claudeengine/askend.go:87`

**Issue:** A denied or timed-out call reaches only `PostToolBatch`, which fires once every call of the batch has ended.
If a denied write shares its batch with a ten-minute shell command, the session reads asking for those ten minutes.
The entry asks for release when the call ends, denied and timed out included.
`doc.go` says "An ask ends when its call ends", which is not true in this case.

### [LOW] An interrupted ask stays open

**Location:** `internal/shuttleengine/sessionstate.go:291`

**Issue:** The interrupt marker replaces the asking state but leaves the ask in `openAsks`.
If a background fork then asks and its call ends, `openAsks.Any()` is still true because of the old ask.
The fork's ask is newer than the interrupt, so the marker does not release it either, and the session reads asking until the next turn starts.

### [LOW] An idle notice after an ask end is ignored

**Location:** `internal/shuttleengine/sessionstate.go:213`

**Issue:** The idle notice counts as a contradiction only when the newest signal is a turn start.
After a turn start, an ask and its end, the newest signal is the ask end, so the session keeps reading busy although Claude reports it idle at its prompt.

### [NIT] The doc promises more than the fold restores

**Location:** `internal/shuttleengine/doc.go:282`

**Issue:** `applySignal` restores only a turn end that the first ask replaced.
A session that read idle-fresh or unknown before the ask reads as a running turn after it.

## Rejected

- **No hook of the agent's next call ends an ask** (lens code-scope, LOW): `PostToolBatch` runs before the next request to the model, so the ask has ended before any call of a later batch. A call of the same batch can start while the dialog stands, so ending the ask there would hide a waiting dialog. The part that remains is F4.
- **An ask-end record can split another hook's large payload** (lens code-correctness, LOW): the hooks already write to this file in parallel in the same way. The new write happens only while an ask is open, and it does harm only if it lands inside a payload too large for one write. Landing between a stamp and its payload costs at most that line's time.
- **A `permission_prompt` recorded after its call has ended opens a new ask** (lens code-correctness, part of its finding 2): the notice fires only after the dialog has waited about six seconds, so it would have to be answered in the instant the notice is being recorded. The agent's next batch or turn end clears it. The elicitation part of that finding is in F3.
- **`testdata/settings-golden.json` lacks the new hooks** (noted by lens code-affected-set): no Go file reads it, and that was so before this diff.
