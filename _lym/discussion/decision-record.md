## Goal

```markdown
## Seen (2026-12-02)

`septim-farm-trial`'s report (`docs/research/gate/septim-farm-trial-2026-12-02.md`, section "tmux-tier tests on the farm") shows tier2 failing in bulk on Septim's farm:
341 failed of 39 282 in one run (1 241.7 s), 253 of 39 041 in another, all real-tmux tests.
The messages are `no server running on <socket>`, `error connecting to <socket>` and `server exited unexpectedly`, for sockets under the runner's `TMPDIR` on the RAM root.
One `reedengine.test` sat idle for over 16 minutes.
The kernel log held `potentially unexpected fatal signal 6` and `11` for `sh` and `lymfarm` near the run's start,
which points at the runner's namespaces or syscall filter killing the tests' tmux servers.
The same tests pass on Neve.

## Operator decision (2026-12-02)

Diagnose it now, while Septim's farm is up, straight over SSH, and fix it in this run.

## Work

- Septim's WSL2 is reached as root with `ssh -p 2222 root@septim.lan`; the farm server `lymfarm` runs there and connects to Neve's listener.
- Reproduce one failing real-tmux test inside WSL2 the way the farm runner runs it: as `lymfarm-run`, in its namespaces, under its syscall filter, with its `HOME` and `TMPDIR`.
  Then without each of those in turn, to find which one kills the tmux server.
  Read the signal, `dmesg`, the filter's audit lines and `strace` of the tmux server.
- Fix the cause in lym (the farm runner, its filter, or the tmux setup the tests get) and add a test that pins it where a test can.
- Prove the fix with real-tmux tests on Septim.
- Never touch the farm's own tmux session `lymfarm` (socket `/tmp/tmux-0/default`), and never stop `lymfarm` without asking the parent.
- Run any sampler or long watch loop with `run_in_background`, bounded to what it watches; never block the session on one.

## Cap

- Diagnosis over SSH: as many short commands as the cause needs, with at most 20 runs of a single real-tmux test (one `-run` filter each) on Septim.
- Proof of the fix: at most 2 runs of one tmux-tier package on Septim, and 1 `lym gate test --tier 2` call naming that package and a filter.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
