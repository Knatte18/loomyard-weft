---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/orchengine/watcher.go:697
    summary: A role pointer whose inject expired is queued again with the text of its first send, so an away state that changed in between is told wrongly; the other two send paths read it afresh.
    fix: "In stepOutcome, case CreelExpired, set the resent step's text with `Text: w.resentText(*st)` in place of `Text: pending.Text`. resentText (watcher_reload.go:115) reads st.Pending, which markStuck leaves set, and returns every other step's stored text unchanged. Change the line in place, since watcher.go sits at its file-length ratchet of 1145 lines. In resentText's comment, drop \"with no id\", since an expired step has one. Extend TestWatcher_ResumeSendErrorResendsOnce in watcher_test.go: after its last check, call `e.setOutcome(e.lastInjectID(), CreelOutcome{State: CreelExpired, Stall: \"the input box holds a draft\"})`, write the operator away again with slackengine.WriteAway at a later time, tick once, and expect a third `send:` call that ends with the away line of that later time; rename the test so it covers an expired inject too. Unverified: that the new assertion fails without the change to stepOutcome."
  - id: F2
    carries: F7
    severity: LOW
    class: consistency
    location: internal/slackcli/hook.go#typedByOperator
    summary: A slash command typed in an orch's pane does not end the away, and the ruling's four places to say so (help of slack and slack back, docs/overview.md, Known limits) all still say or imply that any typed line does.
    fix: "Change no behaviour. The ruling reads: \"Accept the gap and document it, changing no behaviour: a slash command typed in an orch's pane does not end the away, because the prompt hook cannot tell the operator's from one typed by lym or by \\`lym creel inject\\`.\" State that a slash command does not end the away, with that reason, in four places. (1) internal/slackcli/cli.go, the Long text of the slack group in command(), after \"a line typed in its pane ends it\". (2) internal/slackcli/cli.go, the Long text of backCmd, after \"a line the operator types in the orch's pane ends the away without a mail\". (3) docs/overview.md, the slack entry, after the sentence that opens \"The operator's message to an orch in Slack makes them away from it\". (4) _lym/landing/summary.md, a new bullet under `## Known limits`. The help of `lym slack hook` already lists a slash command, so it needs no change."
  - id: F3
    carries: F8
    severity: LOW
    class: decision
    location: internal/slackengine/keeper.go:489
    summary: An orch's away state is dropped only when the relay retires the orch, so a beam removed on a hub without Slack leaves it behind and a new beam of the same name starts as away.
    fix: "Held for the run's parent; the fixer changes nothing. The choices are to accept the gap, which Known limits of the change description states, or to build a removal of the orch's entry at the beam's own teardown. The arbiter's ruling takes the first: \"Build no removal at the beam's teardown; this leaves the fixer no work.\" It is carried only because a held finding is resolved by an added entry of the decision record, and none was added."
prior:
  - id: F1
    status: resolved
    answer: All four files carry the date 2026-12-23, one shared new server start time and new pane ages, which a hand edit of the format line would not give. TestRecordings_RealTmux has a pass on this tree.
  - id: F2
    status: open
    answer: The stored pointer and the mark are now bare, and typeReloadStep, recoverPending and ResumeContext add the state at delivery. The resend of an expired inject still uses the stored text.
  - id: F3
    status: resolved
    answer: replyHook marks the message before it posts and before it returns on an empty reply, and posts nothing when the mark fails. The two rows of hook_test.go expect the message taken.
  - id: F4
    status: resolved
    answer: away records the state and mails the orch first, then starts the relay and waits. The help, the refusal rows and the awayAtAwait check agree with that.
  - id: F5
    status: resolved
    answer: The change description names the test and its call. The call passed in this review.
  - id: F6
    status: resolved
    answer: awayOnOperatorMessage leaves a present operator alone for a message older than their return, and a `lym back` is dated by its own message. A row of inbound_test.go covers the older message.
  - id: F7
    status: open
    answer: The ruling's premise holds, since typedInstruction empties the prompt of every slash command, but none of the texts it asks for is written.
  - id: F8
    status: open
    answer: Held by the parent, and no entry was added to the decision record that settles it.
  - id: F9
    status: resolved
    answer: The help of stop names a bring-up of the prime and a move of the hub's anchor.
  - id: F10
    status: resolved
    answer: The blast radius reads orch.
  - id: F11
    status: resolved
    answer: The comment no longer names the presence path.
  - id: F12
    status: resolved
    answer: The three case names and the file header speak of the away state.
  - id: F13
    status: resolved
    answer: ensure returns OutcomeGaveUp for a count already at the cap before any write.
  - id: F14
    status: resolved
    answer: The inventory row and the note name the away file.
  - id: F15
    status: resolved
    answer: The HookOutput doc covers a line about the session's state.
---

No finding is blocking. Twelve of the fifteen prior findings are resolved and three are carried.

Checks run on this tree:

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` passed.
- The `tier0` tests of `internal/orchengine`, `internal/slackcli`, `internal/slackengine` and `internal/reedengine` had no failure: 2290 passed and 13 were skipped.
- `TestRecordings_RealTmux` was answered from an earlier pass of this same tree, so this review did not run it again.

### [MEDIUM] An expired role pointer is sent again with the old away state

**Location:** internal/orchengine/watcher.go:697

**Issue:** `typeReloadStep` and `recoverPending` add the away state at the moment they send.
`stepOutcome` does not: when creel reports the inject expired, it builds the step from `pending.Text`, which holds the state of the first send.
An inject expires while the pane is busy or its input box holds a draft.
A draft is what an operator who has just come back leaves there.
When they submit it, the prompt hook ends the away, and the resent pointer then says that they are away and that the orch should ask nothing.
The prompt hook adds nothing to correct it, since it is silent while the operator is present.
The existing tests cover a failed send and a change before the first send, not an expiry.

### [LOW] The slash-command limit is not documented

**Location:** internal/slackcli/hook.go#typedByOperator

**Issue:** The arbiter ruled that the behaviour stays and that four texts state it.
The help of `lym slack` and of `lym slack back`, and the slack entry of `docs/overview.md`, still say that a line typed in the pane ends the away, with no exception.
`## Known limits` of the change description does not mention it.

### [LOW] A removed beam can leave its away state behind

**Location:** internal/slackengine/keeper.go:489

**Issue:** `dropAway` runs only in the relay's `retire`.
The change description states the limit, and the ruling accepts it with no work for the fixer.

## Rejected

These are not blocking, and an incremental round raises a new finding only at BLOCKING, so none is filed:

- `contracts/orchrole/orch-role.md` applies "take the option you recommend" and the overview on return at both levels, while the board entry gives them for `full` and says that at `halts` nothing but Slack changes.
- The row `AwayWithTheButtonOnStartsTheRelayFirst` in `internal/slackcli/toggle_test.go:135` keeps a name from before the away was recorded first.
- When `replyHook` cannot read the creel log, or a turn ends with no `Stop` hook, as an interrupted one may, the operator's message stays untaken and a later turn's reply can go to Slack as its answer.
  After an API error this is the wanted result when the retried turn carries on with the answer.
