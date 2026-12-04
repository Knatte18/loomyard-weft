# Gate shells set only the soft core-file limit

On Unix, every test tier's and build's shell opened with `ulimit -c 0`,
which sets the hard core-file limit to 0 along with the soft one.
A root-mode farm server started under such a shell as user-namespace root failed its first root-mode step with
`farmserve: set the core file size to 1: operation not permitted`,
since raising a hard limit needs CAP_SYS_RESOURCE in the initial user namespace.
The user-namespace root-mode farm test therefore skipped under such a shell.

The prelude in `internal/gaterun/child_unix.go` is now `ulimit -S -c 0`.
Every process the shell starts inherits a soft core-file limit of 0 by default,
so a child that a test ends with SIGABRT or SIGSEGV on purpose writes no core file.
That limit does not stop a dump on a host whose `core_pattern` pipes dumps to a helper, since the kernel ignores 0 there.
The hard limit stays as the caller had it, and a child may raise its own soft limit up to it.

## Design decisions

- `farmserve.LimitCoreDumps` is unchanged, and its guard against core dumps piped to a helper still applies:
  it sets the soft and the hard limit to 1, at which the kernel aborts a piped dump.
  Where the inherited hard limit is above 1, this only lowers it, which needs no privilege.
  A caller without root whose hard limit is already 0 still keeps 0 as both limits.
- `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` pins the new prelude on the shell's command line,
  and now also reads a child's limits: a soft limit of 0 and the test process's own hard limit.
- The package docs of `gaterun` and `gatecli` describe the soft-only limit.

## To check by hand

- On a host that grants the user a subordinate range, and from a shell whose hard core-file limit is at least 1,
  run `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` through the changed shell prelude
  and confirm that it runs and passes instead of skipping on the core-file limit.
  The diff does not show such a run.

## Merge danger

**Door:** two-way
**Blast radius:** gaterun
