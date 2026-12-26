# A task session cannot add or remove a throwaway worktree in the sandbox hub

`sandbox-worktree-from-task` · Note · enhancement, fabric, board

Imported from [issue #563](https://github.com/Knatte18/loomyard/issues/563).

A run whose task was a trial in the sandbox hub needed a throwaway worktree there.
`lym fabric add` refuses a task session in the sandbox hub, and so does `lym fabric remove`.
The note says:

> The trial waited for the orch to make the worktree.

The task's board entry expected the writer to make the worktree itself, so the refusal was found only at run time and the run stalled on its parent.

What to do: either let a task session add and remove a throwaway worktree in a sandbox hub,
or state the limit where a board entry is written, so that an entry does not ask a run for it.

Provenance: csharp-farm-trial/Darn-Write.md
