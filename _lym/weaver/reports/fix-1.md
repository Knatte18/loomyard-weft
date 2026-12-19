Blocked: nothing fixed and nothing committed; the worktree is clean.

**Left: the verify gate's exit 1.**
The verify command stopped before running any test, so it names no failing test and no source change addresses it.
The call's host is farm, and the only listed peer, `septim`, takes no run of this hub:
the farm runs lym build `3c205b29df1f`, this hub runs build `eb04cb4e8217`, and this machine holds no verified release.
`lym gate status` still reported the farm down for this reason when this reply was written.

Running the verify again will fail the same way until one of these happens, all for the operator or parent:

- the farm offers a release this machine installs;
- a newer signed release reaches the farm machine;
- the operator's newer `lym` is installed on `septim` by the peer setup script that `lym peer start` writes, run from a shell outside any lym session;
- another peer that can take tier1 is connected, or the run's gate host is set to this machine.

The committed tree has had no plan-level verify, so this reply says nothing about whether its tests pass.
The journal's batch 21 entry records its after-cut tier1 runs of `websterengine` and `webstercli` passing on this machine with `--host local`.
