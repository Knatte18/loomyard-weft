# Close a beam whose pull request is merged without a merge-in, and finalize it on its own

`beam-ready-own-squash-merge` · Task · bug, feature, landing, dobby · starting · Worktree-Create

Depends on: [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md)

A beam whose pull request was merged on GitHub still needs extra steps to close (issue #528).

## Seen

A beam's branch was brought up to date with `main` by `lym beam merge-parent`, before its pull request was opened.
The pull request was then squash-merged on GitHub, the repository's merge method.
`lym beam ready <beam>` then refused with "the parent branch holds commits the beam lacks", naming `lym beam merge-parent`.
The only commit the beam lacked was its own squash commit, whose tree equals the beam's head,
so a second merge-in task ran with an empty diff only to let the beam close.

## What to do

1. `lym beam ready` accepts a parent whose only commits beyond the beam are its pull request's merge or squash commit,
   or any commits whose combined tree equals the beam's head; it never asks for a merge-in that changes nothing.
   The landing that follows lands without another merge.
2. Once the beam's recorded pull request is merged, lym detects it and finalizes the beam on its own:
   it records the landing, removes the pair and marks the project done, with no separate ready step.
