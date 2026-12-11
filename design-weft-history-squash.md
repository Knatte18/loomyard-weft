# Squash old weft history periodically

`weft-history-squash` · Task · sketch, fabric, git · starting · Worktree-Create

Decision record: [Sketch](decision-weft-history-squash.md)

## Seen

Every board write, record and run state commits to the weft repository, which the Bolt checkout is a worktree of.
On 2026-12-11 `loomyard-weft` held 45,515 commits on Bolt's HEAD,
with `git count-objects -vH` showing a 316 MiB pack, 220 MiB loose and garbage under `.git/worktrees/_bolt/refs`.
The prime repository held 2,391 commits.
The operator does not need weft's history in detail past about a week.

## Idea

A periodic, automatic squash of old weft history, run by lym, never by hand:

- Each day, the commits of the day 7 to 8 days back become one commit; the last week keeps full detail.
  A first run squashes everything older than 8 days into one baseline commit.
- Build it with `git commit-tree` and `git rebase --onto`,
  push with `--force-with-lease`, then `reflog expire` and `gc --prune=now`.
- Run it where no session writes weft, such as at a dobby quiet point or behind a hub-wide lock,
  since a rebase replaying a week of commits takes minutes.
- Every weft checkout, Bolt and each machine's, then realigns on the rewritten branch:
  fetch, and reset to origin when the local head is not an ancestor, after pushing what is pending.
- Other branches and tags on weft must be moved or removed, or they keep the old history alive.
- The remote frees space only after the host's own garbage collection.

Before building it, measure: a plain `git gc` without rewriting may win enough,
and the cost may lie in commit count per operation rather than in pack size.
A force-push of weft is data risk; the design needs a Discussion with the operator.
