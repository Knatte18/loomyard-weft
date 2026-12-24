---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/promptorigin_test.go#TestPromptOrigin
    summary: "The new tests hand-write Claude Code transcript entries, which PATTERN-test-stand-ins forbids: an outside thing's stand-in is a recording with its source, never written by hand. internal/slackcli/hook_test.go repeats the same hand-written entries."
    fix: "Replace the constants remote, queued, typed, system, toolResult and other in promptorigin_test.go, and remoteP1, typedP1 and remoteP2 in internal/slackcli/hook_test.go, with recorded entries. Real ones exist on this machine: session transcripts under ~/.claude*/projects/ whose directory name holds loomyard-LYMHUB have, at Claude Code 2.1.357, user entries with promptSource queued and queueSkipSlashCommands true, queued with no such key, and typed; entries with promptSource system and queueSkipSlashCommands true exist at 2.1.348. Pull them with grep and jq, and only cut: keep the keys the reader uses plus version and timestamp, and drop the message text, the cwd and every other key, since the text is the operator's own. Take the tool-result entry from a turn of one of them. Both packages need them, so put them in one kit under internal/testkit/ that embeds the files, with the source, date and Claude Code version beside each, and have both tests pick and order entries from it by their real prompt ids. Build the EntryNotWrittenYet and long-turn rows by leaving entries out and by repeating recorded ones. Have TestPromptOrigin_Contract compare the promptSource and queueSkipSlashCommands of the live entries with the recorded ones. Unverified: whether a new kit needs an entry in a list of internal/testkit/enforcement_test.go beyond its import rules."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/knockoff.go#knockOffRun
    summary: "An operator-step halt whose hand-back the relay does not take up reaches the operator by no channel: no user note, no post, no chase and no retry. The dobby's post from the stop record was the independent channel, and the diff removes it for this class."
    fix: "Have the dobby make sure of the note from the stop record it already reads. In internal/relayengine add an exported method that takes the same mutex as Hand, takes the slug, the halt key and the halt's error text, runs the operator-step part of holdOperatorHalt over them, and returns an error when the relay record does not read or the first putHeld fails. It is keyed in record.Held as today, so a halt already taken up, or a hand-back that comes later, adds nothing, and a refused hold still files no note. Add a seam for it to KnockOffDeps, wire it in knockOffDeps in internal/beamcli/dobbydeps.go from programs.relay, and call it in knockOffRun on each probe tick the run stands at a halt with settle operator and class operator-step, logging a failure through knockOffFailures so the next tick tries again. Pass stop.reading.Error as the text, since for a batten run's own stop the relay's RunState reads the child's status and not the batten run's. The relay is already called from this step through KnockOff.Orch, so the call adds no new lock order. Extend TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce with the case where no hand-back is handed to the relay and the note is still filed once."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/dobbydeps.go#waitReminderDeps
    summary: "A run waiting at Sampler-Session loses its Slack reminder and gets no user note, though ruling D gives a step at the machine a user note on the board. The new sentence in docs/overview.md that such a step stands as a user note is untrue for this row."
    fix: "File one user note when a running child is first seen at Sampler-Session, and close it once the child leaves the row or the run leaves the listing. Do it in internal/dobbyengine beside readWaits in waitreminder.go: keep the note's slug in the run's entry of the state record, recorded before the note is filed, so a restarted dobby closes it. Build the slug with OperatorStepNote from the run's slug and the row with the child's HistoryLen. File and close through relayengine's FileUserNote and CloseUserNote, wired for every dobby from programs.relay in internal/beamcli/dobbydeps.go, since ActionDeps is wired for the prime's dobby alone. The body names the run, the row and the step: work the session in the run's own window and end it with `lym loom sampler-done`. Keep the row out of WaitReminders.Rows and in AwaitRows. Cover it with a row in TestWaitReminders or beside it in the same table's harness. Unverified: that the board admits the note's close from a beam's relay name; the held-halt notes already file under that name."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/away.go#WriteAway
    summary: "A Slack message sent during a turn whose prompt is still undecided is overridden at the turn's end: the repeat away write keeps Undecided, so the earlier typed line then marks the operator present, and replyHook returns before it posts the answer to their Slack message."
    fix: "In WriteAway, when on is true and the stored state is already on, clear a non-empty Undecided and store it, still reporting changed as false and keeping Since. Newer evidence that the operator is away then outranks the older prompt. The callers that write on true are awayOnOperatorMessage and setAway in internal/slackengine/inbound.go and setAway in internal/slackcli/records.go, and each acts on a message, a command or a click made now. Leave the on false path as it is. Update WriteAway's doc comment, which says only a change drops the undecided prompt. Cover it with one row in the test that covers awayOnOperatorMessage or in TestHook."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:20
    summary: "The operator-facing comment of halt_chase_min still says a stall of any kind is posted to Slack as a knock-off this many minutes after its second chase, which the diff removes."
    fix: "Replace the clause \"a stall of any kind still standing this many minutes after its second chase is posted to Slack as a knock-off\" with: a stall still standing this many minutes after its second chase is posted to Slack only when the orch has been down or has left its mail unread for this many minutes of awake time, once for each such silence. Keep the rest of the line."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/autonomyfold.go#operatorStepLine
    summary: "The upgrade notice tells the operator that a step only they can take reaches them on Slack, which is no longer so."
    fix: "In operatorStepLine drop \"the step reaches the operator on Slack, and\", so the line goes on with the run relay filing one user note on the board naming the step and the commands, and add that nothing goes to Slack. A search of the test files under internal, contracts and docs found none that asserts the old words."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/knockoff.go#knockOffRun
    summary: "A run under a pause or hold keeps the recorded post of a halt it has left, and an operator-step post an older build recorded, so the operator is still reminded of them until the hold is lifted."
    fix: "Before the `if postable` block that calls openPosts, set next.Posts to nil, so a halt that is not postable keeps no post. A halt that still stands under a pause stays postable, since haltKey and the class come from the child and not from the pause, so its post and its reminders go on. The paths that return the recorded memory on a failed read, and holdKnockOffs for a batten run listed as paused, stay as they are."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/slackcli/hook.go#promptLine
    summary: "An undecided prompt is settled before the pane check, so a prompt from a process outside the orch's pane, which the hook otherwise refuses, can end the away: that process's own transcript lacks the prompt."
    fix: "Settle away.Undecided only when the call comes from the orch's pane: read callerPane(c.pane()) before the Undecided block and skip the block when it differs from strand. Leave the refusal of a typed prompt from outside the pane where it is, and let a prompt that is not typed go on to the away line as today."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/actionreports.go#tellAction
    summary: "The slug of an action's user note is recorded only after the note is filed, so a failed state write or a crash between the two files a second note under a new time and leaves the first one open for good."
    fix: "In tellAction, once told.Note is chosen, record it with d.keepActionTold(report.Slug, &told) before FileNote, and return told with the error when that write fails. The next tick then files under the same slug, and FileUserNote skips a note that stands. The write that reportActions makes afterwards stays."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/orchsilence.go#silenceText
    summary: "The post for a down orch can name a wrong time: a silence that began as unread mail keeps its start when the orch then goes down, and the post says the orch has not been running since that earlier time."
    fix: "Word the down case as: the orch of <worktree> is not running, and has not answered since <time>. That holds for both starts a silence can have. Update the expected posts that stallPost builds in the internal/dobbyengine tests to match."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/config.go#HaltChaseMin
    summary: "Four comments still describe the unconditional post after the second chase, or a Slack line for every instruction."
    fix: "In internal/dobbyengine/config.go say of HaltChaseMin that it is also how long the orch must have been silent, and a stall must have stood past its second chase, before that silence is posted. In the same file, above the batchable check, give the reason that still holds: a batched hand-back or chase would leave its stall standing until the report. In internal/dobbyengine/keynames.go replace \"and the second chase from the knock-off post\" with the same silence rule. In internal/stopclass/stopclass.go say in the comment of ReachBoardAndSlack that the Slack line holds only what a text reply can settle."
---

### [BLOCKING] The new tests hand-write transcript entries of Claude Code

**Location:** `internal/shuttleengine/claudeengine/promptorigin_test.go#TestPromptOrigin`, and `TestHook` in `internal/slackcli/hook_test.go`

**Issue:** `PATTERN-test-stand-ins` says of an outside thing, an LLM session named first, that what its stand-in answers "is recorded from the real thing, never written by hand", that a recording names its source beside it, and that no change adds a stand-in the rule forbids.
Both tests write the entries as Go constants, with invented prompt ids and no source.
The reader rests on two undocumented fields of Claude Code, which is the case the rule exists for.
Real entries are at hand.
In this hub's transcripts, user entries with `promptSource` `queued` and `queueSkipSlashCommands` true occur only in the prime orch's sessions, which fits the reader's rule.
The severity follows from the rubric, which makes every violation of a listed constraint `BLOCKING`; I saw no wrong result from the reader itself.

### [MEDIUM] An operator-step halt the relay does not take up is told to no one

**Location:** `internal/dobbyengine/knockoff.go#knockOffRun`

**Issue:** The dobby no longer posts a halt of class `operator-step`, and the note that replaces the post is filed only by `holdOperatorHalt`, when the hand-back passes through the relay.
Two reachable paths miss it:

- `RunPostReceiver` in `internal/orchroute/runpost.go` sends the hand-back straight to the orch when the dobby is not live or the relay's tick record is stale, and creel's fallback moves mail the relay leaves untended to the orch.
- `holdOperatorHalt` returns false when the relay record does not read or write, with nothing recorded as owed.

In both, the orch's role says lym files the note and that the orch never relays such a halt.
The halt's verdict is the operator's, so it is no stall and is not chased.
Before the diff, the dobby's next probe tick posted it from the stop record whatever the relay had done.

### [MEDIUM] A run waiting at Sampler-Session gets neither a reminder nor a user note

**Location:** `internal/beamcli/dobbydeps.go#waitReminderDeps`

**Issue:** The board entry lists the wait reminder at `Sampler-Session` among the posts the operator could not act on remotely, settled "in the run's own pane".
Ruling D gives such a step "A user note on the board, and part of the overview when the operator is back".
The diff takes the row out of the reminders, and nothing files a note for a running child that waits there.
The notes that exist are for operator-step halts, steps an agent asks for and action releases.
The row is also a declared wait, as it was before, so no idle or overrun chase tells the orch.

### [MEDIUM] A Slack message during an undecided turn is overridden at the turn's end

**Location:** `internal/slackengine/away.go#WriteAway`

**Issue:** The operator is away with Remote Control connected and types a line at the machine that the transcript does not hold yet, so it is remembered as undecided and the away stays on.
They leave and write in Slack during that turn.
`awayOnOperatorMessage` calls `WriteAway` with on true, which returns early because the state is already on, and the undecided prompt stays.
At the turn's end the prompt reads as typed at the machine, so the operator is marked present and `replyHook` stops before it posts the answer to the Slack message.
Before the diff the typed line ended the away at once and the Slack message set it again.

### [MEDIUM] The halt_chase_min comment promises a post that no longer comes

**Location:** `internal/dobbyengine/template.yaml:20`

**Issue:** The comment says "a stall of any kind still standing this many minutes after its second chase is posted to Slack as a knock-off".
The dobby now posts only a silence of the orch, once for each.
This is the text an operator reads when setting the key, and the key now also sets how long a silence lasts before it is posted.

### [LOW] The upgrade notice says an operator's step reaches Slack

**Location:** `internal/dobbyengine/autonomyfold.go#operatorStepLine`

**Issue:** The line reads "the step reaches the operator on Slack, and the run relay files one user note on the board".
`knockOffRun` no longer posts that class.

### [LOW] A held run keeps a post it should have dropped

**Location:** `internal/dobbyengine/knockoff.go#knockOffRun`

**Issue:** For a run a pause covers, `next` starts from `holdKnockOffs`, which copies every recorded post, and `openPosts` now runs only when the present halt is postable.
A run that left its halt under the hold keeps the old post, and `openKnockOffs` goes on reminding of it.
The same path keeps a post an older build made for an `operator-step` halt.
The relay holds those runs, so after an upgrade the operator is still reminded of a step at the machine, against rulings D and E.

### [LOW] An undecided prompt is settled for a process outside the orch's pane

**Location:** `internal/slackcli/hook.go#promptLine`

**Issue:** The `away.Undecided` block runs above the `callerPane` check.
A process that claims the strand from another pane has a transcript of its own without the remembered prompt, so the origin reads as pending and `endAway` runs.
The hook refuses a typed prompt from such a process, with the operator staying away.

### [LOW] A user note about an action can be orphaned and filed twice

**Location:** `internal/dobbyengine/actionreports.go#tellAction`

**Issue:** The note's slug holds the time of the tick, and the state record learns it only after `FileNote`.
When that write fails, or the dobby dies in between, the next tick files a second note under a new time.
Nothing closes the first, which asks the operator for a release that may already be made.

### [LOW] The post for a down orch can give the wrong time

**Location:** `internal/dobbyengine/orchsilence.go#silenceText`

**Issue:** `nextOrchSilence` keeps the recorded start when a live orch with unread mail goes down.
The post then says the orch "has not been running since" the time its oldest unread mail was sent.

### [LOW] Four comments still state the old posting rule

**Location:** `internal/dobbyengine/config.go#HaltChaseMin`

**Issue:** The comments on `HaltChaseMin` and `haltChaseMinKey` name the second chase's knock-off post, and the one above the batchable check gives that post as its reason.
The comment on `ReachBoardAndSlack` in `internal/stopclass/stopclass.go` gives Slack one line per instruction, without the limit to what a text reply can settle.

## Rejected

- Lens code-correctness F3, one mail over the hook field stays unread and makes the orch count as silent: creel caps a message's line at 8 KiB, which cannot exceed the 10000 UTF-16 units `lineOverHookField` tests, so the case does not arise.
- Lens code-correctness F7, a missing transcript file reads as the machine: the record says that when the mark cannot be read, the hook does as today.
- The raddle notice that waits for the operator's approval outside parent mode (`internal/loomcli/raddleverbs.go`): `RaddleModeAt` gives a new run only auto or parent mode at every autonomy level, so the orch is the approver wherever approval is asked for. Interactive mode remains only in state an older build recorded.
- An orch busy in a long turn read as silent: the hooks hand over mail at each tool boundary, and a post also needs a stall past its second chase, so only one tool call longer than the bound meets it.
- Two dobbies whose lines go to the same orch may each post its silence: each dobby keeps its own state and posts to its own orch's channel, naming a stall of its own runs.
- `Sampler-Session` in `AwaitRows` changing its stall chases: `declaredWait` reads the reminder rows and the await rows alike, so its chases stay as they were.
- A consumer still relying on the operator verdict for a repeating stop: `landingrerun.go` now asks `RepeatingStop`, and `internal/hubview/inbox.go` follows `Settle`.
