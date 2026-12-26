# Start a goal project with an interview the operator approves

A goal project can now start with a `motif` run that interviews the operator about the whole project.
The operator approves the result in the run's pane, and that writes the goal to the project.
After that they can leave, so the run asks for as much as it can before then.

The new key `motif.discussion.goal_interview` turns this on, set in a task's `run_settings` beside `motif.discussion.interactive`.
The task must stand in the project the interview is for.
Every other run behaves as before and passes over the new row.

## What changes in such a run

- **Discussion-Write** gets an extra section in its prompt.
  The lead reads the project and every dossier it names before its first question, and makes no study of its own.
  It asks what the operator pictures, which examples they like and what would disappoint them.
- **The record** also holds `## Checks` and `## Budget`, in the form `lym board policy goal` gives.
  The discussion check reports what does not fit the form as a `goal-form` finding.
- **Discussion-Bouncer** never waits for the run's parent.
  Where it would escalate, the round passes and the open findings stay in the record's `## Open risks`.
- **Goal-Approval** is a new last row of the motif recipe.
  Its interactive session settles the open findings with the operator and shows them the goal, the checks and the budget.
  The operator approves by typing `approve goal` as a message of its own.

`lym loom goal-propose` checks the record and notes it as the one shown to the operator.
`lym loom goal-approve` then writes the goal, the checks, the budget and the approval to the project in one board write.
The run's entry gets the record, and becomes a Sketch for `raddle` to split, only after that.

## Design decisions

- **Only the operator's own typing approves.**
  `goal-approve` reads the session's newest turn and takes it only when the operator typed the phrase,
  after `goal-propose`, over an unchanged record.
  Mail from another session, a longer message or an older turn is refused.
- **The approval is tied to the record's hash.**
  A record edited after the approval stops the row, and `lym loom resume` puts it to the operator again.
- **Goal-Approval is a new session in the same window**, not the Discussion session resumed.
  It reads the record and the interview's log instead of the earlier conversation.
- **The board copy waits for the approval.**
  For a goal interview the review's approval stores nothing on the entry.
- `lym loom decision add` and `decision replace` are refused while Goal-Approval runs, as they are for Discussion-Write.
- The parent gets one notice when a new approval session starts, saying that the operator is awaited in the pane.

The two raddle verbs now share their row check and error text with the goal verbs, in `internal/loomcli/rowverbs.go`.

## New tests

- `TestReadNewestTurn_TellsTheOperatorsTextFromEveryOther` (`internal/shuttleengine/newestturn_test.go`):
  who typed a session's newest turn, which nothing read before.
- `TestGoalApproveVerb_TakesOnlyWhatTheOperatorTypedOverTheProposedRecord` (`internal/loomcli/goalverbs_test.go`):
  when an approval is taken or refused.
- `TestRecordGoalApproved` (same file): when a stored approval still stands.
- `TestGoalApproval_IsDoneOnlyOnTheOperatorsApproval` (`internal/loomshed/goalapproval_test.go`):
  how the new row ends.

`TestWithProjectDirective` is now `TestWithDiscussionDirectives`, and also covers the goal interview's section of the prompt.
The test count baselines of `internal/shuttleengine`, `internal/loomcli` and `internal/loomshed` are raised for these.
Other cases are rows in existing tables.

## To check by hand

No goal interview has been run from start to end with a live agent.
Run one in a hub with a test project that names a dossier, and check these:

- The lead reads the dossier before its first question.
- An open review finding reaches the operator in the Goal-Approval pane.
- `approve goal` typed there writes the goal, checks and budget to the project, and `lym board goal <slug>` shows them.
- The same words sent by mail from another session are refused.

## Merge danger

**Door:** two-way
**Blast radius:** motif
