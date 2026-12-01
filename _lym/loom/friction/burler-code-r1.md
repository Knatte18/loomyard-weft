# Fixing code round 1 of the fabric core records and guards part

The remeasure finding (F3) depends on a checkout of the commit before the restructure that lies outside the task's worktree.
It existed when the round started and had been removed by the time every other finding was fixed, which the finding's own fix requires first, so only its fallback could be applied.
A before checkout meant to serve review fixes should stay until the part's review loop ends.

The test-shrink finding (F4) had no named sites. Finding enough safe deletions took three search subagents and was the largest cost of the round.
