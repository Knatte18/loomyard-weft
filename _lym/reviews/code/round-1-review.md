---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/tmuxrec/testdata/session-start-stop.json:230
    summary: "The four tmux recordings were edited by hand to hold the new toggle line, which PATTERN-test-stand-ins forbids: a recording is taken from the real thing, never written by hand."
    fix: "Record all four again from real tmux: run `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write <absolute path of internal/testkit/tmuxrec/testdata>` in the foreground, which rewrites session-ends.json, session-not-started.json, session-paste.json and session-start-stop.json. Then run the same call without -tmuxrec.write and commit the four files. In `_lym/landing/summary.md`, drop the bullet of `## To check by hand` that says they were edited by hand and that the test was not run. This review recorded them into a scratch directory with that call: the first differing lines of each file were the date and the tmux session times, and the test passed over the committed files."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/watcher_reload.go:110
    summary: "The pointer typed after a clear, a compact or an auto-compaction states the away state read when it was stored, which may have changed since, so an orch can be told the operator is away when they are present."
    fix: "Add the state when the pointer is delivered, not when it is stored. Store the bare pointer: drop WithPresence from the PendingResume assignments in watcher.go:1096 (startClearing), watcher_compact.go:54 and watcher_reload.go:36 (startAutoReload). In typeReloadStep, send `CreelStep{Text: WithPresence(w.paths, st.PendingResume)}`. In ResumeContext (resumecontext.go), take the bare text in every branch, write that bare text to the ResumeMark, and return WithPresence(p, text) in every branch, the resuming one included. hookDelivered then still compares mark.Text with PendingResume, both bare, and a state change between the hook and the watcher no longer makes them differ. Correct the comments of ResumeContext, startReload and State.PendingResume that say the stored pointer carries the line or is sent verbatim. Update the tests that expect the line inside PendingResume or the mark: the pending-pointer row and the mark check of the ResumeContext table in resumecontext_test.go, and the `pointer += operatorLine` setup of TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped in watcher_test.go, whose marks become bare while the typed line keeps the state; check the PendingResume comparisons at watcher_test.go:1116 and 2410 too. Extend that last test with a row whose away state changes after the reload starts. Unverified: that each moved assertion still fails once the code it covers is broken."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/slackcli/hook.go#replyHook
    summary: "When the turn that read the operator's Slack message ends with no final text, or its post fails, the message stays unanswered, so the next turn's unrelated reply goes to Slack as the answer."
    fix: "Bind the answer to the turn that read the message. In replyHook, move the `reply == \"\"` return to after latestUnanswered, and call slackengine.MarkAnswered as soon as unanswered is not zero, before any post; return nil after it when reply is empty, then post. When MarkAnswered fails, return its error without posting, and reword that log text, which says the next reply goes to Slack too. The log text of a failed post, that the reply is lost to Slack, is then true. A turn an API error cuts ends in StopFailure, which claudeengine/settings.go:585 gives a recording hook, so by claudeengine/doc.go:413 it never reaches this hook. In hook_test.go change the rows StopWithNoReplyDoesNothing (now wantAnswered 5) and StopWhosePostFailsIsRefusedNamingTheReceiverAndStaysUnanswered (rename it, wantAnswered 5). Unverified: that the changed rows still fail once the code they cover is broken."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/slackcli/cli.go:632
    summary: "With the slack button on, a press of away or `lym slack away` leaves the operator present when the relay cannot start or make its first creel read, so a Slack fault still decides whether the orch may ask an operator who has left."
    fix: "In (*slackCLI).away, call c.setAway(orch, true) right after awayOrch succeeds, before the button is read. Then read the button; when it is on, run ensure and, for OutcomeStarted and OutcomeLive, awaitFirstRead as today, and add the relay field. Wrap an error of those steps so it says that the operator is away from the orch but the relay is not reading its mail, with the way forward to run `lym slack away` again, which repeats the relay steps and sends no second notice since nothing changed. Update the help of awayCmd, which says a relay that cannot read its mail refuses the verb. In cli_test.go, rename the refusal row ARelayThatMadeNoFirstReadKeepsTheOperatorPresent and give it wantAway hub:orch and one notice, change the awayAtAwait check of the outcomes table to expect hub:orch, and check the refused-verb rows near line 878. Unverified: that the changed assertions still fail once the code they cover is broken."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The changed test TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet was not run by the writer's verify call, and the change description does not name it among what was not run."
    fix: "Under `## To check by hand`, add a bullet that names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` and the call that runs it: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`. This review ran that call and it passed."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/inbound.go#awayOnOperatorMessage
    summary: "A Slack message written before the operator came back, read late or retried, sets them away again, since the message's own time is ignored."
    fix: "Pass the message's TS to awayOnOperatorMessage. There, read the state with ReadAway(in.geom.AwayPath, orch) first and return without a write when the operator is present, Since is not zero and compareTS(message.TS, slackTimestamp(away.Since)) is below zero; both helpers are in package slackengine (api.go:586 and inbound.go:234). A failed read follows the function's existing episode path and holds no message. Correct the comments of handle and awayOnOperatorMessage. Extend the existing inbound test of the operator's message setting away with one case, a message older than the return."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/slackcli/hook.go#typedByOperator
    summary: "A slash command the operator types in the orch's pane does not end their away and gets the away line, though the board entry says a line they type there ends it."
    fix: "Choose one. Accept the gap: say in the help of `lym slack back` and of `lym slack hook`, in docs/overview.md's slack entry and under Known limits of the change description that a slash command does not end the away. Or build what is missing: HookInput empties the prompt of every slash command (typedInstruction in internal/shuttleengine/claudeengine/signals.go), so the hook would need the command's name from the engine, and would have to except the commands lym types itself, such as `/clear`, `/compact` and `/reload-plugins`."
  - id: F8
    severity: LOW
    class: decision
    origin: handler
    location: internal/slackengine/keeper.go:489
    summary: "An orch's away state is dropped only when the relay retires an orch with a channel, a button or a bridge, so a beam removed on a hub without Slack leaves it behind and a new beam of the same name starts as away."
    fix: "Choose one. Accept the gap, which the change description already lists under Known limits. Or build what is missing: a removal of the orch's entry at the beam's own teardown, which works with no relay; dropAway is unexported in package slackengine, so it would need an exported form, and the teardown site was not read and is unverified."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/slackcli/cli.go#stopCmd
    summary: "The help of `lym slack stop` lists what ends the stop and leaves out the prime's bring-up and an anchor move, which both call EnsureRelay and so clear it."
    fix: "In stopCmd's Long text, add the prime's bring-up and a move of the hub's anchor to the list of what starts the relay again. Evidence: internal/orchcli/start.go relayStarter and internal/fabriccli/anchordeps.go:303 call slackengine.EnsureRelay, whose doc says it clears the operator's stop."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius names slack alone, while the diff also changes the orch's role text, launch and resume pointers, prompt hook and status bar toggles."
    fix: "In `## Merge danger`, set the line to `**Blast radius:** orch`. Keep the door at two-way."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubgeom/hubgeom_test.go:527
    summary: "The comment on TestSlackGeometry still says the presence path lies in the credential directory; that path is gone."
    fix: "Reword the line to: The token, socket lock and switch paths lie in the credential directory."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/waitreminder_test.go:56
    summary: "Case names still speak of the removed presence values: TerminalPresenceGetsNoneAndReturningRemindsAtOnceOfAWaitPastTheInterval, AReturnToSlackRemindsAtOnceWhateverTheLastReminder and APresenceThatDoesNotReadGetsNone."
    fix: "Rename them to APresentOperatorGetsNoneAndGoingAwayRemindsAtOnceOfAWaitPastTheInterval, GoingAwayAgainRemindsAtOnceWhateverTheLastReminder and AnAwayStateThatDoesNotReadGetsNone, and correct the file header on line 1 where it speaks of the presence."
  - id: F13
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/slackengine/start.go#ensure
    summary: "The restart cap was reordered though nothing asks for it: a relay already at the cap now rewrites the relay state with the same count at every dobby tick, where it wrote nothing before."
    fix: "In ensure's second whileAway block, first return OutcomeGaveUp with a nil error when current.StartFailures is at or over maxStartFailures, then return OutcomeWaiting on `now.Before(current.NextStartAt)` alone, as before the change. Keep countStartFailures, and drop its case for a count already at the cap, with the comment line that describes it, since ensure then never calls it there; the zero LastSpawnAt case stays."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules/mail-board.md
    summary: "The stand-in inventory still lists a bogus presence file in toggle_test.go and names presence files in the note below the slackcli table."
    fix: "In the slackcli table, change the row to a malformed away file that simulates slackengine's away file, and in the note below it write away in place of presence."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/engine.go:291
    summary: "The HookOutput doc says its text is claimed creel mail alone, while the prompt hook now passes the away line through it."
    fix: "Reword the sentence to say that mail is the text handed to the session once, such as claimed mail lines joined by newlines or a line about the session's state."
---

# Round 1 review

The change builds what the board entry and the added decision ask for: away per orch, the notices, the one line per turn, the stated state, the relay and reminder gates, and the one `auto` toggle.
One rule of the repository is broken, by how the tmux recordings were changed, and that makes the verdict BLOCKING.
The two faults that matter most in use are F2 and F3.

Driven in this round:

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passed.
- `TestRecordings_RealTmux` passed over the committed recordings, and once more while recording into a scratch directory, since removed.

No live orch session was driven, so the prompt hook's added line was judged by reading.

### [BLOCKING] Tmux recordings edited by hand

**Location:** `internal/testkit/tmuxrec/testdata/session-start-stop.json:230`, and the same line of the three other recordings
**Issue:** `pattern/PATTERN-test-stand-ins.md` says "What it answers is recorded from the real thing, never written by hand."
The change description says the four recordings were edited by hand, and no commit carries a `Pattern-Departure:` trailer.
The content is right: a fresh recording differed first in its date and session times, and the readings agree with real tmux.
The breach is in the method, and every breach of a PATTERN rule blocks.

### [MEDIUM] A stored pointer can state an old away state

**Location:** `internal/orchengine/watcher_reload.go:110`
**Issue:** `startClearing`, the compact phase and `startAutoReload` store the pointer with the state in it, and `typeReloadStep` sends it as stored.
Between the two lie the wait for `/clear`, the plugin reload and the skill load.
An operator who comes back in that time is still reported as away, and `promptLine` adds nothing while the operator is present.
The board entry asks that lym always states the current state, "since a summary may hold an old one".
The same split can also make the session-start hook's mark differ from the stored pointer, so the pointer is delivered twice.

### [MEDIUM] Another turn's reply can go to Slack as the answer

**Location:** `internal/slackcli/hook.go`, `replyHook`
**Issue:** `Answered` moves only after a successful post.
A turn that read the operator's message and ended with no text, or whose post failed, leaves the message unanswered.
The next turn, started by other mail, then posts its own reply.
The board entry says "No other turn's reply goes."

### [MEDIUM] Away depends on the relay when the button is on

**Location:** `internal/slackcli/cli.go:632`, `away`
**Issue:** the verb starts the relay and waits for its first read before it records the state, and a failure there refuses the whole verb.
The operator has pressed `away` and left, and the orch still reads them as present and may ask in the pane.
The board entry makes away and slack separate controls, and names away belonging to Slack as the first fault to mend.

### [MEDIUM] A changed test is missing from the account of what was not run

**Location:** `_lym/landing/summary.md`
**Issue:** the writer's verify call did not run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, whose ratchet the diff lowers, and the description names only `TestRecordings_RealTmux`.

### [LOW] An old Slack message sets the operator away again

**Location:** `internal/slackengine/inbound.go`, `awayOnOperatorMessage`
**Issue:** a message written while the relay was down, or one being retried, is read after the operator typed in the pane.
The write uses the present time and ignores when the message was written.

### [LOW] A typed slash command does not end the away

**Location:** `internal/slackcli/hook.go`, `typedByOperator`
**Issue:** the engine empties the prompt of every slash command, so the hook cannot tell the operator's from lym's own.
The orch is told the operator is away in a turn the operator started.

### [LOW] A removed beam can leave its away state

**Location:** `internal/slackengine/keeper.go:489`
**Issue:** only the relay's retire step drops the state, and it visits no orch known from the away file alone.
The change description discloses this; the choice to accept it belongs to the parent.

### [LOW] The help of `lym slack stop` is incomplete

**Location:** `internal/slackcli/cli.go`, `stopCmd`
**Issue:** a prime's bring-up and an anchor move also clear the stop and start the relay.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md`
**Issue:** a fault here also reaches how every orch starts, resumes, reads its role and shows its bar, with Slack off too.

### [LOW] Stale comment in the geometry test

**Location:** `internal/hubgeom/hubgeom_test.go:527`
**Issue:** it names a presence path that no longer exists.

### [LOW] Test case names of the old model

**Location:** `internal/dobbyengine/waitreminder_test.go:56`
**Issue:** three case names use presence values that are gone, while the cases set the away state.

### [NIT] The restart cap was reordered unasked

**Location:** `internal/slackengine/start.go`, `ensure`
**Issue:** the answers are the same, but a relay that gave up now has its state rewritten at every tick.

### [NIT] The stand-in inventory names the presence file

**Location:** `docs/research/no-fake-other-modules/mail-board.md`
**Issue:** the test it lists now writes a malformed away file.

### [NIT] The `HookOutput` doc is too narrow

**Location:** `internal/shuttleengine/engine.go:291`
**Issue:** it describes creel mail alone.

## Rejected

- An idle wake could count as a line the operator typed (lens code-correctness, F3).
  The wakes listed in `docs/research/loom/darn-writer-anatomy-2026-11-08/prompts.tsv` open with `<task-notification>`,
  whose prompt `typedInstruction` empties, so the hook reads them as not typed and adds the away line.
  `docs/research/reed/reed-hooks-exploration.md` records that the prompt hook fires for such notifications.
  That it fires for a mail wake is not shown by a test, which the change description says under Known limits.
- The change description is wrong that the relay stays down until the operator starts it again (part of lens code-affected-set, finding 2).
  A bring-up of the prime is the operator's own start; the help text's list is what needs the correction, as F9.
- `RelayState.Stopped` as unrequested scope.
  The old stop relied on the machine's presence record, which the board entry drops, so the new mark is forced.
