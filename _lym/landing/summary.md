# Review someone else's branch as a sampler task in its own session

`lym review <branch|pull request number>` files a sampler task that reviews a branch origin already holds, and releases it.
The review runs in a pair of its own, with its agent in that pair's reed session, reached with `lym reed attach`.
It replaces `lym pr review` and `lym pr remove`, which are gone with `internal/prcli`, `internal/prreview`, the review-pair record and the agent window beside the prime's orch.

## What changes

- **Board.** A task carries `origin_branch` and, when there is one, `review_pull_request`.
  Only a sampler task takes them, or a note until it is promoted. Both count as scope, so a running review keeps its branch.
- **Filing.** `internal/reviewtask` reads the pull request or takes the branch name.
  The slug defaults to the branch name's last segment, and `--slug`, `--profile` and `--model` override the defaults.
  A pull request's title and description go into the task's body, the description as a quote the agent is told is no instruction.
- **Start.** The dobby starts a ready review ahead of the release queue, past `beam.max_runs` and `beam.hub_max_runs`.
  A review takes no run slot, since it waits on the operator for as long as the branch stands.
  An open front task, a pause, the task headroom and the account admission still hold it.
- **Pair.** The code branch tracks origin's at its tip.
  The records branch is forked from the hub's own; before, an author's records branch of the same name on origin was adopted.
  The pair's origin record carries a new `review` mark.
- **Nothing is pushed.** Both push paths and the pusher start skip a marked pair, and the origin reconcile judges none of its branches.
  Every removal of it is local, and cancel and cleanup never archive or delete a branch on origin for it, also when the slug is the author's branch name.
- **Review diff.** The Code-Review perch stays off unless the task's profile or settings turn it on.
  When on, it diffs from the merge base with origin's default branch, which is fetched as the pair is made.
- **End.** The recipe's `Describe`, `PR-Review` and `Finalize` rows carry a new gate, `sampler.land`, on by default.
  A review is always seeded with it off, so the run ends without landing anything.
  The pair then stands while origin holds the branch or the pull request is open, and the dobby removes it locally after that.
  A failed read of origin or GitHub keeps the pair.

## Design decisions

- **What ends a review was open.** `lym loom sampler-done` ends the session and the run, and the pair stays until the branch is gone.
  If the branch goes while the session is still open, the Sampler-Session row notices within about five minutes and ends itself.
- **A halted review is not ended that way.** Its pair stays until the run is resumed or cancelled.
- **The records branch is not pushed either.** It is named after the author's branch, so a push could collide with the author's own records.
  A review therefore lives on one machine and cannot be adopted by another.
- **Uncommitted paths** of a pair the dobby removes are kept under a local snapshot tag, and its records under a local set-aside tag.
- `wire.go` and `dobbydeps.go` each gave up functions to new files, to stay within the file length ratchet.

## Testing

New and changed tests compare the refs of both origins before and after the pushes and removals of a review pair.
They also cover the filing and its refusals, the start order, the row gates, the seeded settings and the end of a session whose branch is gone.
The tests compile and vet clean; they had not been run when this was written.

## Merge danger

**Door:** one-way
**Blast radius:** fabric

- `board.json` gains two fields and a pair's origin record gains one.
  An older build does not know the mark, so it would push a review pair's branches under the author's name.
- Review pairs made by `lym pr review` carry no mark.
  Remove each with `lym pr remove <number>` before this is installed; afterwards the dobby sees them as ordinary orphan pairs and archives their tips on origin.
