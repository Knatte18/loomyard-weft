# Review any remote branch, PR or not, in its own pair and session

`review-branch-own-session` · Note · feature, fabric, reed, shuttle

## Seen

`lym pr review <number>` makes the review pair `pr-<number>` over a pull request's head branch, as `internal/prreview` documents.
On 2026-12-15 its review agent opened as a window beside the prime's orch, not in a session of its own.
The operator wants the review in its own worktree and its own session, as any task's pair has.

A colleague also asked the operator to look at a branch that had no pull request.
lym had no way to do that: `lym pr review` takes only a pull request number.

## Idea

Attach any branch origin holds, with or without a pull request, to a review pair of its own in this hub,
and open a review agent there in the pair's own reed session, never a window of the prime's session.

- `lym pr review` takes a pull request number or a remote branch name.
  A branch with no pull request gets the same pair as a pull request's head branch:
  its code branch tracks origin's branch, nothing is pushed to the author's branch, and removal is local.
- The pair is named after the pull request or the branch, so one review pair per reviewed branch.
- The review agent runs in the pair's own session, reached with `lym reed attach` from the pair, like a task's.
- No beam: a review pair is a plain pair with a recorded review entry, not a parent of runs.
- The dobby keeps a branch's pair while origin holds the branch, as it keeps a pull request's pair while the pull request is open.
