# Let the operator or an orch correct a running beam project's body

A beam project whose run had begun its project record refused every edit of its body, from any session, the operator's included.
A plain typo in the body of a running project therefore stayed until the beam ended,
and the only workaround was to append a reading note to the project record.

## What changes

- `checkRunLocks` takes a `correctsBody` flag.
  When it is set, a body change on a beam project that `ProjectRecordHeld` accepts passes;
  every other run-lock rule stays as it was.
  A board write sets it from the writing session: the operator, who has no strand name, or an orch thread.
- Any other session's body edit is still refused with a `*ProjectRecordLockedError`.
  Its message now names both ways forward: `lym loom decision add <slug>` for a scope change,
  and the operator or an orch, through `lym board upsert`, for a correction of the body's wording.
- An accepted body edit on such a project returns a record warning from `UpsertTaskReporting`.
  It says the runs under the beam read the project record, never the body, so the edit does not reach them,
  and names `lym loom decision add <slug>` for an edit that changes scope.
- The by-entry replay of a local board commit onto origin passes the flag as set (`replayCorrectsBody`).
  A commit names no writer, and the local write that made it already judged whether its writer may correct the body.

## Design decisions

- The board cannot tell a wording fix from a scope change, so it does not try.
  The gate is who writes: the operator, or an orch acting on the operator's word, may correct the body,
  and the warning reminds them that a scope change belongs in the project record.
- The body and the project record stay separate stores.
  Updating the record together with the body was the other option the request named;
  it would have the board write a record that lives in the beam's worktree and is owned by the decision verbs, so it was left out.
- A run agent of a member task keeps the refusal, since its edits are the ones the record lock exists to stop.

## Tests

`TestRunLock` gains a writer per row.
The record-held rows that refused a body edit now write as a run agent and still refuse, with the message checked for both ways forward.
New rows show the operator's correction accepted with the record warning, and an orch's and a beam orch's correction accepted.

## Merge danger

**Door:** two-way
**Blast radius:** board
