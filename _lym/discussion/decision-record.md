## Goal

```markdown
## What was seen

The operator finds that most of what reaches Slack is something they cannot act on remotely, or something the orch settles without them.
Remote Control on the orch's session serves them better than Slack for conversation; knock-offs on Slack are fine.

The hub's creel log shows nine posts to the Slack program from 2026-12-14 to 2026-12-24, at autonomy `full`:

| Posts | What | Who can settle it |
|---|---|---|
| 4 | a run's third halt at one row (classes `landing`, `budget-escalation` and `unnamed` twice) | the orch |
| 1 | an agent's question left unanswered past its second chase | the orch |
| 2 | `split ready`, a raddle split waiting for approval | the orch at `full` |
| 1 | a tenter approval | the operator, at a terminal on the machine |
| 1 | a wait reminder for a run at `Sampler-Session` | the operator, in the run's own pane |

Where they come from:

- `internal/stopclass/stopclass.go`: the settlement table gives most halt classes to the operator at the third halt at a row, at every autonomy level.
- `internal/dobbyengine/knockoff.go`: posts those halts, and any stall that stands past its second chase.
- `internal/dobbyengine/doc.go`, "The wait reminders": reminds of each wait and each open knock-off while the operator is away.
- `contracts/orchrole/role-raddle-split.md` and `contracts/stencils/autonomy/autonomy-reach-board-and-slack.md`:
  have the orch post splits, and every item put to the operator at `full`.
- `internal/dobbyengine/actionreports.go`, added after the count above:
  for an action whose script has `operator_release`, a failure and a draft whose waits are all met go to the operator as a knock-off.
  The release itself is made in the hub view or a shell outside any lym session.

## Design

The operator had this built on 2026-12-24.

Slack gets only what needs the operator's decision and can be answered in text.

- A third halt at a row goes to the orch, which posts it only when it cannot settle it.
- An unanswered question or a standing stall keeps chasing the orch.
  Slack gets one post when the orch does not answer at all, since the orch itself is then down.
- A step that needs the operator at the machine is a user note on the board and part of the overview when they are back.
  It gets no Slack post and no reminder.
- The orch approves a split itself at `full`, and posts none.
- A pull request ready to merge still goes to Slack,
  as does a choice the autonomy table gives the operator, when a text reply can settle it.

## Away and Remote Control

A line typed in the orch's pane ends the operator's away, and a message sent through Remote Control counts as one.
An operator who is away and writes through Remote Control is therefore marked as back with each message.
It happened on 2026-12-24.

A message sent through Remote Control must not end away (operator, 2026-12-24).
A line typed at the machine still ends it.

What a session of Claude Code 2.1.357 shows:

- The `UserPromptSubmit` hook input names no source: a Remote Control message looks like a typed one there.
- The transcript, whose path the hook input holds, marks each user message.
  A line typed at the machine has `promptSource` `typed`, or `queued` with no `queueSkipSlashCommands` when typed during a turn.
  The four messages known to come through Remote Control have `promptSource` `queued` and `queueSkipSlashCommands` true.
- The hook input's `prompt_id` equals the transcript's `promptId`, so the hook can find its own message.

Claude Code's documentation names no field for a prompt's source.
It documents `CLAUDE_CODE_BRIDGE_SESSION_ID`, set in a hook's environment while Remote Control is connected.
That tells of the connection and not of the message, so the hook can skip the lookup when it is unset.

The orch's prompt hook looks its message up in the transcript and leaves away on when it carries the Remote Control mark.

To settle in the work:

- Whether the transcript holds the message when the hook runs; if not, decide at the turn's end instead.
- Whether anything but Remote Control sets `queueSkipSlashCommands`.
- The field is Claude Code's own and may change, so a contract test covers it.
  When the mark cannot be read, the hook does as today.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-24): What goes to Slack at autonomy full

Decision:

The operator settled on 2026-12-24 what goes to Slack at autonomy `full`. This wins over the entry's body where they differ.

| | What | Where it goes |
|---|---|---|
| A | A run's third halt at one row | The orch settles it. Slack gets a post only when the orch cannot settle it |
| B | An agent's question left unanswered, or a standing stall | The orch is chased. Slack gets one post when the orch does not answer at all |
| C | A raddle split waiting for approval | The orch approves it. No post |
| D | A step at the machine, such as a tenter approval or the release of a deploy action | A user note on the board, and part of the overview when the operator is back. No post and no reminder, also when something important stands still until then |
| E | Reminders of what still waits | Only for what the operator can answer in text |
| F | A pull request ready to merge | Posted, as today |
| G | A choice only the operator can make, which a text reply can settle | Posted, as today |

Nothing is posted when work is done or has landed, as today.

A message sent through Remote Control does not end away; a line typed at the machine does.

Rationale: The operator agreed to the whole list in chat on 2026-12-24

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - halt-chase-min-comment-stale (class consistency, severity MEDIUM, open in rounds 1)
  - operator-step-halt-without-handback-untold (class design, severity MEDIUM, open in rounds 1)
  - sampler-session-wait-no-note (class scope, severity MEDIUM, open in rounds 1)
  - slack-message-keeps-undecided-prompt (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
