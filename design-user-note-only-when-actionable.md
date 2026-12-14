# File a user note only for a step the operator can take now

`user-note-only-when-actionable` · Task · enhancement, heddle, board · starting · Worktree-Create

## Problem

The shipped board policy (`internal/heddleengine/board-policy.md`, Notes) files a `user` note for a step only the operator can take,
and lets an entry wait on it through `depends_on`, even while the step itself waits on another entry.
Such a note stands in the operator's list (`lym board list --text --label user`) while there is nothing they can do yet.

## Design

The operator's rule for every hub (operator, 2026-12-14):
a `user` note is always a task for the operator, a step they can take now, and it stands on the board only while that holds.

- A step that waits on another entry is filed once that entry lands, never before, with no `depends_on` of its own.
- An entry that must wait on that step is parked until the step's note is filed,
  its park reason naming the step and the entry it waits on.
- Close a `user` note done on the operator's word that the step is taken, or once the step shows done.

Rewrite the `user` note bullet of the shipped board policy to say this, in one place,
and bring every shipped stencil that tells an agent to file a `user` note, such as the triage agent's, into line with it.
