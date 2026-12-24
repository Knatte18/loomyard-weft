# Post to Slack only what the operator can answer in text

Slack used to get a post for every kind of wait, also those the orch settles itself and those that need the operator at the machine.
Now a post means that a text reply settles something.
The two exceptions are the merge-ready pull request, which is posted as before, and an orch that does not answer at all.

What changes for each kind of wait:

- **A run's third halt at one row** goes to the orch, which posts only when it cannot settle the halt.
  Halts of an owner and steps at the machine still outrank it in the settlement table.
- **An unanswered question of an agent, or a standing stall**, is chased to the orch.
  Slack gets one post for each silence of the orch: its session is down, or it leaves its mail unread past the bound.
- **A raddle split waiting for approval** is the orch's to approve.
  The split-ready knock-off kind is removed.
- **A step at the machine**, such as a tenter approval or the release of an operator's own action, becomes a user note on the board.
  It gets no post and no reminder, also when the run stands still until the step is done.
  A note about an action is closed when the action moves on.
  The orch reads the open user notes to the operator when they are back.
- **Reminders** cover only halts posted for a text reply and a pull request in review.
- **A message sent through Remote Control** no longer ends the operator's away, since its sender is not at the machine.
  A line typed at the machine still does.

The role texts, stencils, glossary, overview and the two `PATTERN` files for the relay and the action scripts say the same.

## Design decisions

- An orch that reads its mail but settles nothing is chased and never posted for.
  Only the orch can judge whether a text reply would settle such a stall, so it writes that post itself.
- The silence reading uses a new creel verb, `unread-since`.
  A creel daemon from before this change refuses the verb.
  The reading then fails, and no silence is posted until that daemon is replaced.
- Claude Code marks a Remote Control message in the session's transcript with `promptSource` "queued" and `queueSkipSlashCommands` true.
  Both are needed: a line queued at the machine has the first alone, and a prompt Claude Code submits itself can have the second.
- It is not known whether the transcript always holds the message when the prompt hook runs, so the hook works either way.
  A prompt that is not there yet is remembered in the away record, and settled at the turn's end or at the next prompt.
  When that ends the away at a turn's end, the orch is told by mail.
- When the mark cannot be read, the prompt ends the away, as before.
  The lookup is skipped when `CLAUDE_CODE_BRIDGE_SESSION_ID` is unset.

## Tests

- `promptorigin_test.go` with `TestPromptOrigin` covers which transcript entries mark a message as sent through Remote Control.
  No test of `claudeengine` covered where a prompt came from.
- `promptorigin_contract_test.go` with `TestPromptOrigin_Contract` checks the same mark against real transcripts.
- `TestSettle_GivesARepeatingStopToTheOrch` replaces `TestSettle_ReadsOperatorThenLymThenOrch`, whose order no longer holds.
- The expectations of the removed posts and reminders are rewritten to the user notes and to the single post for a silent orch.

## To check by hand

`TestPromptOrigin_Contract` was not run, since it needs two messages sent by hand to a session with Remote Control connected.
Send `origin contract: remote` from another device, type `origin contract: machine` at the machine, and then run the test.
Run it again after an update of Claude Code, whose own fields the mark is.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
