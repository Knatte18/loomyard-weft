# Warn when a task body asks its run for hub setup steps it is refused

A run's session is refused three steps:
`lym fabric clone` outside its own sandbox root, a hub-wide config write, and creating a task.
A task whose body asked its writer to clone a sandbox hub, configure it and start a run there
stopped mid-run, and those steps had to be taken from outside it.
This change catches such a body when the task is filed, so the steps move into the setup done before the run starts.

## What changes

- `internal/boardengine/outsidesteps.go` holds the check.
  It splits a task's body at blank lines and asks, per paragraph, for each step:
  - cloning a hub: a form of "clone" and the word "hub";
  - writing hub-wide config: a form of "config" and "hub-wide" or a hub named as another, new, sandbox, trial, second or fresh hub;
  - creating tasks or starting runs on another hub: "task" or "run" and such a hub.

  The warning names each step found once and says the operator or the hub orch takes it before the run starts.
  Notes, projects, done tasks and hardener tasks get none; a hardener run clones hubs inside its own worktree.
- `Board.UpsertTaskReporting` runs the check when a write files a task, turns an entry into a task or changes a task's body,
  and `Board.PromoteTo` runs it on the task a promote makes.
  Both return the text in a new `StepsWarning` field beside `RecordWarning`.
- `lym board upsert` and `lym board promote` join both warnings into the envelope's existing `"warning"` key, one per line,
  and their help says what the warning names.
- The package doc gains a section on the check.
  The TypeScript hub trial's study records this finding as acted on, in its preamble and its index entry.

## Design decisions

- The check warns and never refuses.
  It reads wording, so a body that only describes such a step, as an incident report does, also gets the warning;
  a refusal on that basis would block legitimate filings.
- It matches within one paragraph, so words far apart in a long body do not combine into a false step.
- An edit that leaves both the body and the kind alone stays silent, so retitling or relabelling a flagged task does not repeat the warning.
- No profile gains the power to build a hub: the refusals stay as they are, and the fix is at filing time.
- `lym board upsert-batch`, an upsert with `--record-file`, and writes from the board's web page do not report the warning.
  The batch verb and the web page report no per-entry warnings today, and the record-file path replaces an existing entry's record rather than filing one.

## Tests

`TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun` drives upsert and promote on an in-memory board.
It pins the exact warning for a body asking all three steps, for hub-wide config alone, for a body edit adding a step and for a promoted note.
It pins silence for a note, a hardener task, a body asking nothing, words split across paragraphs and a title edit.

## Merge danger

**Door:** two-way
**Blast radius:** board
