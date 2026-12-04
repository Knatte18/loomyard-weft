# Gate shells set only the soft core-file limit

Every tier's and build's shell opened with `ulimit -c 0`, which lowers the hard core-file limit to 0 along with the soft one.
A process under such a shell could then never raise its core limit again.
A root-mode farm server started there as user-namespace root failed its first root-mode step with
`farmserve: set the core file size to 1: operation not permitted`,
since raising a hard limit needs CAP_SYS_RESOURCE in the initial user namespace.
So the user-namespace root-mode farm test always skipped under a gate shell.

The prelude in `internal/gaterun/child_unix.go` is now `ulimit -S -c 0`.
No process the shell starts writes a core dump by default, a child a test ends with SIGABRT or SIGSEGV on purpose included,
and the hard limit stays as the caller had it, so a child may raise its own soft limit up to it.

## Design decisions

- `farmserve.LimitCoreDumps` needs no change.
  It sets soft and hard to 1; with the hard limit now left above 0, that only lowers the hard limit, which needs no privilege.
  Every farm server and runner still ends at 1, soft and hard, so a core dump piped to a helper is still aborted.
  Under a caller whose hard limit is already 0 it behaves as before.
- The spawn test `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` now pins the prelude text on the shell's command line,
  and also reads the soft and hard limits from a child of the shell: soft 0, hard equal to the test process's own.
- The package docs of `gaterun` and `gatecli` describe the soft-only limit.

## Merge danger

**Door:** two-way
**Blast radius:** gaterun
