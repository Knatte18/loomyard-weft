# Send to Slack only what needs the operator and can be answered in text

`slack-only-answerable` · Note · enhancement, slack, dobby, orch, stencil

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

## Proposed design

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

Proposed: an away the operator set lasts until they end it, whatever is typed in the pane.
