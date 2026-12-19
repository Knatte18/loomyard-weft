# Guard gate fix — reply 1

No code failure to fix; no commit made.

## Left: tier1 could not be placed

The report lists no failing test.
Guard tier0 passed every test it discovered (111 passed, 0 failed, 0 skipped).
The gate failed because tier1 found no peer to run it:
the farm on `septim` runs lym build `eb04cb4e8217`, while this hub runs build `5853f43432d0`,
and this machine holds no verified release.

Rerunning `lym gate test --gate darn-guards` gave the same refusal; tier0 reused the earlier pass.

Clearing it is the operator's step, outside any lym session and outside this worktree's code:
install the matching `lym` on the farm machine through the peer setup script that `lym peer start` prints,
or let a newer signed release reach the farm, or connect another listed peer (`lym gate status` shows them).
Once a peer can take tier1, rerun the gate.
