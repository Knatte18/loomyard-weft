# Keep an outsider's issue off the board until the operator vets it

An issue that an account other than the hub's own opened or commented on used to become a note marked `outsider_text`.
Triage, the sweep and tidy skip such a note, so it sat on the board with no run and no line saying why.
Intake now leaves the issue open on GitHub, writes nothing from it to the board,
and reports it as waiting for the operator's vetting.
Once vetted, it is imported as an ordinary note that triage covers.

## What changes

- `Board.ImportIssue` refuses an untrusted issue with `WaitsForVetting`, and the refusal names the way forward.
  `intake import` takes a new `"vetted":true`, which lets the import through.
  Only the operator's session or an orch's may pass it.
- From the intake agent's strand, `intake list` prints such an issue as a number under `waiting`, with no title, body or comments.
  The strand's `import` and `close` refuse it, also when the outsider's comment arrived after the listing,
  and the board guard refuses a new note that names it.
- `intake start` prints `waiting` beside `issues`, and starts no agent when every open issue waits.
- The agent's report has a `waiting` line for each such issue.
  The `[dobby intake]` line names them from the intake record's verdicts.
- The prime's dobby used to drop outsider issues from its listing without a word.
  It now hands them to the agent with the trusted ones, or posts the line itself when the listing starts no agent.
  `State.Intake.Waiting` remembers what a line has named, so each issue is named once.
- The intake stencil, the orch's intake role, the autonomy text, the board skill and the docs describe the new flow.

## Design decisions

- **No import sets `outsider_text` any more.**
  The strand no longer sees an outsider's text, so its other notes need no mark when an issue beside them waits.
  The field, its carry-over in a merge and the triage skips stay for entries already on a board, whose text nobody vetted.
- **The line reads the record, not the report**, so an agent that forgets a `waiting` line hides nothing.
- **The operator may still close** an outsider's issue as noise without vetting it; only the intake agent may not.
- **A vetted import reads the issue afresh.**
  A comment added between the operator's reading and the import is carried in unseen.

## To check

- No test was run while this was written; the changed packages build and pass `go vet`.
- `intake start` over a mix of trusted and waiting issues has no test of its own; the case where all wait has one.
- Notes already marked `outsider_text` on a board are not changed, and triage still skips them.

## Merge danger

**Door:** two-way
**Blast radius:** intake
