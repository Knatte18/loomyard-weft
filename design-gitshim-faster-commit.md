# Make a commit through the git shim fast

`gitshim-faster-commit` · Task · enhancement, git · draft

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md)

## Seen

A `git commit -m` of one changed file takes about 201 ms through the git shim and the broker, against 5 ms with the real git
(`internal/gitshim` package doc, Neve, 2026-12-14).
For one commit, `internal/fabricengine/hostgitrequest.go` reads the facts its admission judges:
the own branch, HEAD and unfinished operations;
for a stage, a walk of the worktree for nested repositories under the ignore rules;
for a reset, or a move of the branch, the floor (origin's tip or a merge base) and the reflog.
It then runs the stage, the commit and the compare-and-swap of the branch, each a git CLI process,
and reads the commit's line to print as git does.
The shim runs the repository's commit hooks inside the tent first, and each forwarded step is one round trip to the broker:
`commit -a` is two.

## Idea

Make the brokered commit fast while keeping it synchronous:
the agent's next `git status`, `git log`, commit and gate all read the commit, and a refusal must reach the agent at once.
Writes stay on the git CLI, for the reasons `internal/gitrepo/doc.go` gives.

Measure first where the time goes, step by step, the hooks apart from the broker.
Then cut what the measurement shows costs most.
Candidates to start from:

- one broker round trip for a stage and its commit;
- the facts read in-process, as HEAD, the own branch and refs already are,
  and the floor and reflog checks only for an operation that can move the branch backwards, never for a plain commit;
- no walk for nested repositories on a commit of an index already staged, only on `add`;
- one git process for the commit, in place of several small ones.

The run looks for other causes and fixes beyond this list on its own,
and its change description gives the figures before and after.
