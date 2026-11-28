# Fixing the push and origin review, round 1

F11's proposed assertion could not work, and showing that took several gate runs.
Shed maps the run id `self` to the worktree's own run directory, so no reconcile distinguishes a working `Reserved` adapter from a broken one.
My first version relied on a missing Bolt replayer and passed a mutation check run with `-run`,
but another test in the package registers the replayer for the whole process, so in a full run it guarded nothing.
A mutation check belongs on the whole package, not on a filtered run.
