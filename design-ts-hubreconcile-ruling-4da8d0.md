# Decision for ts-hubreconcile: Accept the missed 5 s tier1 target and make no further speed cut in this task; the fixer runs `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v` twice for tier 0 and twice for tier 1 on the final commit, one at a time in the foreground, replaces the change description's After rows and the Slowest tier1 test row with those runs, and keeps the note that the 5 s target is not met and what its floor is.

`ts-hubreconcile-ruling-4da8d0` · Note · enhancement

The arbiter of run ts-hubreconcile ruled finding F4 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept the missed 5 s tier1 target and make no further speed cut in this task; the fixer runs `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v` twice for tier 0 and twice for tier 1 on the final commit, one at a time in the foreground, replaces the change description's After rows and the Slowest tier1 test row with those runs, and keeps the note that the 5 s target is not met and what its floor is.

Follow-up, which the run does not wait on: A later task may move the serial hub template build in TestEnsure_WithoutANotifierOrAWorkingSeam off the parallel tests' critical path and cut TestEnsure_StaleWalk, to chase the 5 s target.
