# Verify fix 2

No source fix made; the worktree is clean and holds no new commit.

## Left: the gate never ran a test

The verify exited 1 before any test ran.
The call's host is farm, and the only listed peer, `septim`, refuses this hub's runs:
its farm runs lym build `3c205b29df1f` while this hub runs build `eb04cb4e8217`, and this machine holds no verified release.
The log names no failing test or package, so no code failure exists to fix.

Clearing it is the operator's step, outside any lym session, as the gate's own way forward names:
install a matching `lym` on `septim` through the peer setup script that `lym peer start` prints there,
let a newer signed release reach the farm, or connect another peer that can take tier1 (`lym gate status` lists them).
Alternatively, the hub's gate runs can stay on this machine until the builds match.
Rerunning the verify unchanged will fail the same way until one of those happens.
