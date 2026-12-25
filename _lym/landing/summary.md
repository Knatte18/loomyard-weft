# Fix six faults in `lym gate test` and its farm placement

Calls to `lym gate test` could fail, or report too little, for reasons unrelated to the code under test.
This fixes what was left of six such faults.

Farm placement:

- A placement message names the step that needs a peer, such as `guard tier0` or `vet tier0`, and no longer the tier alone.
  A run whose command takes only the packages with tests of its tier asks for no peer when its packages hold none.
- In a call that keeps off the hub's machine, or a `farm-first` one, a lease that a draining listener withdrew
  no longer fails the run at once: it goes to another peer, or waits for the same one.
  Each peer gets this second chance once per placement of the run.
- A peer that refuses runs, as after a build mismatch, is passed over,
  and the output names it and the cause while another host can take the run.
- A crash of a Go toolchain program on a farm machine, such as a compiler panic, judges no code.
  The run is repeated before any cold fixer starts, and the output names the machine and its toolchain.

A call that keeps off the hub's machine still never falls back to it.
Its rerun prefers another peer and takes the machine that failed it only when no other is up.
There, a repeated crash is a farm fault.
A crash that a second farm machine repeats is a failure of the code.

Verdicts and reports:

- The sleep-seconds allowance is `3·√(base+4)`, up from `3·√(base+1)`: 6 seconds at a baseline of 0, where it was 3.
  Sleep time is sampled, and runs of an unchanged tree differed by more than the old allowance.
- The file length guard also runs under the `card` and `batch` gate keys, for a change that touches a Go file,
  so a file over the cap fails where it is written and not first at landing.
- The report names every file a cold fixer changed, committed or not, read from the worktree rather than the fixer's reply.
  This includes a fixer an earlier run left.

Closes #549
Closes #548
Closes #542
Closes #540
Closes #539
Closes #538

## To check

- A fast listener restart, where the new listener is up before the call reads the refusal.
  `handOver` in `internal/gatecli/farmroute.go` keeps a peer whose connection is newer than the farm attempt.
  Its `TestPlacement` row uses a simulated farm, so compare it with how a real listener restart behaves.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose markers this changes, was not run.
  Run it with `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
