# Make away a state of each orch, and give the bar one auto toggle

Whether the operator is away used to be one record for the whole machine, and only Slack read it.
Writing to one orch in Slack made the operator away for every orch, every turn's reply then went to Slack,
and an orch at `full` still put questions to an operator who was not there.

Away is now a state of each orch, kept in the hub's `.lym/slack/away.json`, and it works on a hub with no Slack setup.

**What changes it**

- The `away` toggle, `lym slack away` and `lym slack back` change it for the orch of that worktree.
  `lym away` and `lym back` in an orch's Slack channel do the same.
  Each such change mails that orch one notice.
- A message the operator writes to an orch in Slack makes them away from it, and a line typed in its pane ends that.
  Neither sends a notice of its own.
- No change reaches another orch.
  The old machine record is no longer read, so every orch starts as present.

**What the orch is told**

- While the operator is away, the prompt hook adds one line to each turn that starts for another reason, such as mail.
  The Claude prompt hook's standard output therefore now reaches the session; its errors are still discarded.
- The pointer after a start, a restart, a compaction or a reload always states away or present.
- The orch role says what away changes: ask nothing the autonomy table gives the orch, note each choice,
  and give one overview when the operator is back.
  `docs/overview.md` no longer says that `full` means an absent operator.

**What reaches Slack while away**

- Only the reply that answers the operator's own Slack message is posted, beside knock-offs and their reminders.
- The dobby's reminders read the away state of its own orch.
  The relay is started while the operator is away from any orch whose slack button is on.

**The status bar**

- The toggles stand in the order `RC`, `slack`, `auto`, `away`.
- `auto` replaces the `halts` and `full` buttons: lit red at `full`, unlit at `halts`, and a click switches the level.
- A task's session draws no `away` toggle.

## Design decisions

- The answer to a Slack message is found in the creel log: the latest message from the relay that the orch has read
  since the operator went away and has not answered.
  An answer that comes in a later turn is the orch's to post, and the role says so.
- `lym slack stop` no longer changes away.
  It marks the relay as stopped, and the dobby leaves it down until the operator starts it again.
- `lym slack away` starts the relay and waits for it only when that orch's slack button is on.
- A click on `auto` passes the level to set, not "switch", so a second click before the bar redraws does not undo the first.
- `lym slack status` lists the away orchs under `away`, in place of the field `presence`.

## Known limits

- An orch's away state is dropped when its Slack channel is retired.
  A beam removed on a hub without Slack leaves its state behind, and a new beam of the same name would start with it.
- The away line depends on Claude Code running the prompt hook for the turn that mail starts in an idle session.
  Nothing in the repository's tests shows that it does.

## Tests

`TestAwayIsEachOrchsOwn` is new and replaces `TestPresence`.
`TestAutonomyStateWords_TellEachLevel` and `TestAutonomyLevelsByName_HoldTheTwoLevelsAlone` replace the tests of the two buttons.
The other cases extend existing tests.

## To check by hand

- The tests were compiled but not run while writing this change.
- The four recordings in `internal/testkit/tmuxrec/testdata` were edited by hand to hold the new bar format.
  `TestRecordings_RealTmux` compares their readings with a real tmux.
- In a live session: click `auto` and `away`, then send mail to an idle orch while away and look for the added line.

## Merge danger

**Door:** two-way
**Blast radius:** slack
