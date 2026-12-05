# Decision for finalize-uncommitted-leftover: Keep the diff's undo route; the Describe row's clean gate holds the lead until it puts a stray edit back and names the defect in the description, which settles the leftover in the row that made it, without an unreviewed commit after Code-Review.

`finalize-uncommi-ruling-80cab0` · Note · enhancement

The arbiter of run finalize-uncommitted-leftover ruled finding F2 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Keep the diff's undo route; the Describe row's clean gate holds the lead until it puts a stray edit back and names the defect in the description, which settles the leftover in the row that made it, without an unreviewed commit after Code-Review.

Follow-up, which the run does not wait on: The fixer's self-check deferred a LOW gap, a tier-1 test in internal/shedrecipe showing that describeEntry swaps in the undo clean gate on a dirty worktree; a later task may add it.
