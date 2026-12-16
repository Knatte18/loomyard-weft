# Make a commit through the git shim fast

`gitshim-faster-commit` · Note · enhancement, git

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md)

## Seen

A `git commit -m` of one changed file takes about 201 ms through the git shim and the broker, against 5 ms with the real git,
and a passed `git rev-parse HEAD` takes 14 ms through the shim against 1 ms (`internal/gitshim` package doc, Neve, 2026-12-14).
The broker's commit runs many git processes in a row: the stage into a private copy, the tree in a private index,
`commit-tree`, and the compare-and-swap of the branch.

## Idea

Make the brokered commit fast while keeping it synchronous:
the agent's next `git status`, `git log`, commit and gate all read the commit, and a refusal must reach the agent at once.
Measure where the time goes first, then cut the process count, such as by doing the steps in the daemon in one pass.
