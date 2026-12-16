# Review an existing branch as a sampler task in its own pair

`review-branch-own-session` · Task · feature, fabric, reed, shuttle · running · Code-Burler-Review

## Seen

`lym pr review <number>` makes the review pair `pr-<number>` over a pull request's head branch, as `internal/prreview` documents.
On 2026-12-15 its review agent opened as a window beside the prime's orch, not in a session of its own.
The operator wants the review in its own worktree and its own session, as any task's pair has.

A colleague also asked the operator to look at a branch that had no pull request.
lym had no way to do that: `lym pr review` takes only a pull request number.

## Design (operator, 2026-12-16)

A review is a task on the board that runs the `sampler` recipe over a branch origin already holds.

- A task carries a field naming an existing branch on origin, with or without a pull request.
  When its run starts, the pair is made over that branch the way `lym pr review` makes it today,
  through `fabricengine.AddOptions.OriginBranch`:
  the code branch tracks origin's branch at its tip, no branch is forked, and the add pushes nothing.
  The records branch is the hub's own.
  Nothing is ever pushed to the author's code branch, and removal is local, as `lym pr remove` does.
- The task's slug is free of the branch's name.
  A branch name may carry a prefix, such as `hanf/<name>`, and a slash, which a slug cannot hold;
  the slug defaults to the branch name's last segment.
- The review agent is the sampler's agent, in the pair's own reed session, reached with `lym reed attach` from the pair.
  It never opens as a window of the prime's session.
- `lym pr review` takes a pull request number or a branch name, and files and starts such a task.
  A pull request's task body carries the pull request's title and description.
- Sampler's Code-Review perch stays off by default.
  A profile for review tasks may turn it on.
  The perch reviews the diff from the merge-base with the default branch to the branch's tip,
  against the task body: what the operator was asked to review, and the pull request's description when there is one.
- The dobby keeps the pair while origin holds the branch, or while the pull request is open,
  and tears it down locally once neither holds.
- No beam: the review task is a plain pair, not a parent of runs.
