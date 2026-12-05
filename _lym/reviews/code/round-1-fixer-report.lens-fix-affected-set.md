Lens fix-affected-set: I found no gaps in the sets under F1, F3, F4 and F6.

- **F1 and F6, callers of `dropPiecer` and `sendOwedLine`:** every call site is covered. `piecer.go:420` checks the returned error before recording the settle. The sites at 505, 551 and 562 discard it with `_ =`, which is deliberate: the next tick retries the drop. `sendOwedLine` is called from `piecer.go:411`, which now runs only on probe ticks, and from `piecer.go:536`, the hand-on. A failed send there is not counted unless `d.probeDue` holds.
- **F4, worktree-wide beam keys:** `beamsetting.PiecerKey` and `beamsetting.PiecerTimeoutMinKey` are the only keys the Goal added, and both are now in `unnamedBeamKeys` at `finalize.go:963`. The other keys in `beamsetting.go` that the list omits, such as `RunWatchKey` and `PlanAheadKey`, predate this change and are outside it.
- **F3, statements of the exclusion:** `docs/overview.md:2191` already names all three exclusions, and the fix brought `role-autonomy.md:150` in line with it. `role-autonomy.md:37` and `:175` describe who answers a hand-back or a question and make no claim about batten rows, so they are not stale.

Tool calls made:
1. One Bash call with three greps. It covered the callers of `dropPiecer` and `sendOwedLine`, the beam key constants with their users, and the doc sentences that list the chase exclusions. My context held only the edited hunks, not the repository-wide sites.

I created no throwaway repository.
