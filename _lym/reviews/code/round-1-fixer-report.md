---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The note's slug is kept in a new top-level map of the dobby's state record, not in the run's entry: `recordOwed` in internal/dobbyengine/passes.go drops a run's entry as soon as the run leaves the listing, which is one of the two moments the note must be closed."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed change in `WriteAway` is made, and `awayOnOperatorMessage` also leaves a message written before the undecided prompt was remembered: a Slack message read late would otherwise clear the prompt of an operator who is at the machine. The away record gained `undecided_at` for that."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The pane check guards the turn-end hook as well as the prompt hook: guarding only the prompt, as proposed, left a process outside the orch's pane ending the away one step later through `replyHook`."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: new kit `internal/testkit/promptrec` holds five transcript entries cut with jq from real sessions, with date and Claude Code version.
  `TestPromptOrigin` and `TestHook` pick and order them, and `TestPromptOrigin_Contract` compares live entries with all five.
  internal/testkit/enforcement_test.go needs no entry for the kit: it imports nothing the rules deny.
- F2: `Relay.HoldOperatorStep`, called by `knockOffRun` on each probe tick over an operator-step halt.
  A halt taken up that way notes its error text where it names no step.
- F3: new internal/dobbyengine/rownote.go files and closes the note of a child at `Sampler-Session`.
  The board admits the close from a relay's name: `checkRelayWrite` in internal/boardengine/taskguard.go allows any change of a user note.
  `waitReminderDeps` moved to internal/beamcli/dobbywaits.go to keep dobbydeps.go under its length ratchet, whose entry is lowered to 1010.
- F4, F8: as in the dispositions.
- F5, F6, F10, F11: text changes as proposed.
- F7: `knockOffRun` drops the recorded posts of a halt that is not postable.
- F9: `tellAction` records the note's slug before it files the note.
- The test-count baseline of `internal/dobbyengine` is raised by one, for the two subtests of `TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce`.

The gate ran `lym gate test --guards` over the changed packages together, green before the commits, not once per commit.

### Red-checks

Each of these failed with the code it covers broken, and the break was restored:

- `TestPromptOrigin/LineQueuedAtTheMachine`: the reader ignoring `queueSkipSlashCommands` answered `remote`.
- `TestHook/PromptFromOutsideTheOrchsPaneLeavesTheUndecidedPrompt`: with no pane check the away ended.
- `TestHook/StopFromOutsideTheOrchsPaneLeavesTheUndecidedPrompt`: with no pane check at the turn end the away ended and a notice was mailed.
- `TestAwayIsEachOrchsOwn`: with the repeat not clearing, the undecided prompt stayed.
- `TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce/HandBackNeverReachesTheRelay`: with no call of the hold, no hold and no note.
- `TestWaitReminders`, both row-note rows: with the close removed, nothing was closed.
- `TestKnockOffs_StallChase`, the rows that post a down orch: with the post's words changed, the posts mismatched.

Not covered or not run:

- `TestPromptOrigin_Contract` is run by hand only and was not run, so neither it nor its new assertions are red-checked, and it has not confirmed the new recordings.
  Running it is the operator's call.
- The late-message check of F4 in `awayOnOperatorMessage` has no test.
- F7 and F9 have no test of their own.

## Self-check

- fix-code-consistency, LOW, the package doc and `hook` help of slackcli left out the new conditions: fixed as proposed.
- fix-code-consistency, LOW, no contract held the `Provider` and `ToolResult` recordings: fixed as proposed.
- fix-code-correctness, MEDIUM, the turn-end hook had no pane check: fixed as proposed.
- fix-code-correctness, LOW, the note of a halt taken up first misstated what the hand-back said: fixed.
- fix-proposal, MEDIUM, the same turn-end hook gap: fixed, merged with the one above.
- fix-proposal, LOW, a late-read Slack message cleared the undecided prompt: fixed.
- fix-proposal, LOW, the same note wording: fixed, merged with the one above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
