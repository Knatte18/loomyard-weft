# Gate shells set only the soft core-file limit

`gate-core-limit-soft` · Task · bug, gate, farm

Depends on: [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md), [`farm-rootmode-userns-test`](design-farm-rootmode-userns-test.md)

## Seen (2026-12-04, farm-rootmode-userns-test)

Every gate tier shell opens with `ulimit -c 0` (`internal/gaterun/child_unix.go`, `coreDumpsOffPrelude`), which sets the hard core-file limit to 0 as well as the soft one.
A root-mode farm server started under a gate as user-namespace root then fails its first root-mode step,
`farmserve: set the core file size to 1: operation not permitted`,
since raising a hard rlimit needs CAP_SYS_RESOURCE in the initial user namespace.
The user-namespace root-mode test therefore skips under every gate run.

## Idea

The prelude sets only the soft limit, `ulimit -S -c 0`, so no process the shell starts writes a core dump by default and a child may still raise its own soft limit up to the hard one.
Update the prelude's docs in `gaterun` and `gatecli`, and check that `farmserve`'s `LimitCoreDumps` pipe-helper guard still holds.
