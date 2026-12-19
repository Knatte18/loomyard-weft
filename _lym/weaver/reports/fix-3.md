# Verify fix 3

No code fix: the verify failure is not a code failure, so I left it.

## Left: the verify gate's tier1 run never started

The verify command `lym gate test --wait --gate webster` exited 1 before any test ran.
The log names no failing test.
Its last line is a host error: the call's host is farm, and the one listed peer, `septim`, refused the run.
The farm on `septim` runs lym build `3c205b29df1f`, this hub runs build `eb04cb4e8217`, and this machine holds no verified release.

No source edit clears this, so I made no commit.
The fix belongs to the operator, on the peer:
install the hub's `lym` build on `septim` (the peer setup script that `lym peer start` writes, run from a shell outside any lym session),
or let a newer signed release reach the farm, or connect a peer that can take tier1 (`lym gate status` lists them).
After that, Weaver's next verify run judges the committed tree.

The worktree is clean. HEAD is `7787449a9`.
