# Route tented git writes through a git shim and the broker

`tent-git-writes-via-broker` · Task · sketch, shuttle, creel, fabric, git · starting · Worktree-Create

Decision record: [Sketch](decision-tent-git-writes-via-broker.md)

## Seen

A tented agent holds write grants on the shared git directory's `objects/`, `refs/` and `logs/`,
since it commits with plain `git commit`.
By mistake or on purpose it can therefore delete the object store, or move or delete any branch, `main` included,
breaking git for the prime and every worktree of the hub until a fresh clone.
Asking agents to commit through a lym verb does not hold: they run `git commit` by habit (operator, 2026-12-13).

## Idea (operator, 2026-12-13)

The agent notices nothing:

- A `git` shim stands first on PATH in every tent.
  Read commands pass through to the real git.
  Write commands, such as `commit`, `branch`, `reset`, `tag` and `update-ref`, go through creel's strand broker
  to lym outside the tent, which runs them through lym's own commit paths, the ones its runs use daily,
  and refuses what the run may not do, such as another branch's refs, a deletion or a rewrite of pushed history.
- The tent drops the write grants on the shared git directory, so the real git called by its full path fails;
  that is the backstop against going around the shim, never the agents' daily path.
- Programs that call git themselves, such as Go, npm and pre-commit hooks, reach the shim too,
  so it passes through every form they use.

A plan lists the git commands agents run in recent runs before choosing which the shim forwards.
