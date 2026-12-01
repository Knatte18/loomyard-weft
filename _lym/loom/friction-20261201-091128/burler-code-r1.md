# Fixing code review round 1 of the records-history check

F3 asked for a measurement at the merge base, but a fixer may make no second checkout to build it.
The installed `lym` happened to match the merge base in the verb's sources; without that, the figure could not have been taken.

Two rule slips. I ran one read-only `git -C _lym rev-list --count` to size the records branch, against the rule on `_lym` paths.
A self-check fork made a throwaway repository under `.scratch` and was denied removing it, so `.scratch/follow.QboudM` remains.
The fork boilerplate allows throwaway repositories "outside the target" without naming where, and `.scratch` sits inside the worktree by path.
