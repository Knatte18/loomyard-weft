# tmux-tier tests fail in bulk on the farm

`farm-tmux-tier-fails` · Note · bug, gate, farm

## Seen (2026-12-02)

`septim-farm-trial`'s report (`docs/research/gate/septim-farm-trial-2026-12-02.md`, section "tmux-tier tests on the farm") shows tier2 failing in bulk on Septim's farm:
341 failed of 39 282 in one run (1 241.7 s), 253 of 39 041 in another, all real-tmux tests.
The messages are `no server running on <socket>`, `error connecting to <socket>` and `server exited unexpectedly`, for sockets under the runner's `TMPDIR` on the RAM root.
One `reedengine.test` sat idle for over 16 minutes.
The kernel log held `potentially unexpected fatal signal 6` and `11` for `sh` and `lymfarm` near the run's start,
which points at the runner's namespaces or syscall filter killing the tests' tmux servers.
The same tests pass on Neve.

## Idea

- Find why a tmux server dies under the farm runner: run one real-tmux test on the farm and read the signal, the filter's log and the namespace setup.
- Until it is fixed, the farm takes no tmux tier: the placement sends tier2 to the caller's machine.
