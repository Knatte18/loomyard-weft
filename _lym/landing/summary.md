# File a user note only for a step the operator can take now

A `user` note is the operator's list of steps only they can take.
The shipped board policy let an agent file one for a step that itself waited on another entry,
so the list held steps the operator could not yet take.

## Change

- `internal/heddleengine/board-policy.md`: the `user` note bullet now states that such a note is a step the operator can take now,
  and that it stands on the board only while that holds.
  A step that waits on another entry is filed once that entry lands, never before, with no `depends_on` of its own.
  An entry that waits on the step depends on its note once filed, and stays parked until then,
  its park reason naming the step and the entry the step waits on.
  Closing the note is unchanged: on the operator's word, or once the step shows done.
- `contracts/orchrole/orch-role.md`: the orch's own `user` note bullet restated how to file, wait on and close the note.
  It now defers to the board policy's rule, so the rule lives in one place.

## Design decisions

- The triage agent's stencil was checked and left unchanged:
  it sets `triage_skip` on notes that need the operator, but never tells an agent to file a `user` note.
  The orch role is the one shipped text besides the board policy that does.
- Who sets the park stays as the board skill says; the policy states only that the waiting entry is parked.

## Merge danger

**Door:** two-way
**Blast radius:** instructions
