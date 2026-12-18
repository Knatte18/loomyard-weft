# costkit: count I/O, page faults and context switches per package

CPU time rises with the machine's load, so a package can read well over its baseline while its git calls barely move.
`internal/tendercli` read 6.6 CPU seconds over a baseline of 3.8 while its git calls rose from 1,228 to 1,235.
`internal/testkit/costkit` now also reports counts the kernel keeps, which need no root.

## What changes

On Linux the cost line carries a new `kernel` object in `testcost.Counts`, a `*KernelCounts`, nil off Linux:

- `read_bytes`, `write_bytes`, `read_calls` and `write_calls` come from `/proc/self/io` (`rchar`, `wchar`, `syscr`, `syscw`).
  They cover the binary and every child it reaped.
- `minor_faults`, `major_faults`, `voluntary_switches` and `involuntary_switches` come from `getrusage(RUSAGE_CHILDREN)`.
- `Cost.Add` sums the counts, and `gateslot`'s baseline lowers each one on its own (`KernelCounts.Lower`).
  A measurement without kernel counts keeps the baseline's, and a baseline without them takes the first ones measured.
- The counts ride in `Counts`, so they reach `lym test cost:` lines, `package-baselines.json` and `lym gate report`'s `package_costs`.
  `internal/gatecli` gains only a comment in `ratchet.go` and a doc line in `doc.go`, and no code.
- The ratchet's `costCounts` does not list them: they are recorded and reported, and no call is judged against them.
  CPU time stays a count compared on the same machine only.

## Reaping daemons

A daemon a test starts, such as a tmux server, is reparented away from its starter, and its figures went to init.
`costkit.Start` now makes the binary a child subreaper (`PR_SET_CHILD_SUBREAPER`), so the binary adopts such an orphan and counts it once reaped.

- The kernel hands an orphan to the subreaper's main thread.
  A package-level `init` locks the main goroutine to that thread, and no test runs on the main goroutine.
  So every child of the main thread is an adopted orphan.
- On each `SIGCHLD` until `Report`, the kit reaps the main thread's exited children, read from `/proc/<pid>/task/<pid>/children`.
  It never reaps a child a test started, so that child's own `Wait` still gets its status.
- The reap uses a new `proc.IsZombie`, which `proc.IsRunning` now calls.
  It reports false on Windows.
- Where the kernel lists no thread's children, the binary does not become a subreaper.
  A failed `prctl` says so on stderr.
- `DiscountBuild` also takes the build's page faults and context switches off the run's.
  The build's I/O stays in, since the kernel keeps no reaped child's I/O apart.

## Measurement

`docs/research/speed/kernel-count-spread-2026-12-18.md` records ten tier2 calls of `internal/reedengine` on one machine with `--host local`, with its spread per count beside CPU time's.
Two earlier calls measured an older build of the kit, whose reaper let an orphan stay a zombie while a test polled it, and one of them failed on that.
They are not among the ten, and the ten all passed.
The calls ran under different loads: wall time ranged from 7.3 to 33.3 seconds.

| count | coefficient of variation | largest over smallest |
|---|---|---|
| CPU seconds | 8.5 % | 1.285 |
| minor faults | 0.2 % | 1.005 |
| write calls | 0.3 % | 1.010 |
| read bytes | 0.8 % | 1.023 |
| voluntary switches | 1.7 % | 1.055 |
| read calls | 1.9 % | 1.056 |
| write bytes | 2.7 % | 1.084 |
| major faults | 28.1 % | 2.233 |
| involuntary switches | 31.9 % | 2.661 |

Six counts moved far less than CPU time; major faults and involuntary switches moved more, so they stay unjudged.
The study's gating suggestions are open and nothing acts on them here.

## To check by hand

- The kernel counts are one package on one machine.
  A package dominated by git processes, and a second machine such as Septim, were not measured, and the study says gating waits on them.
- The reaping and the new `proc.IsZombie` ran only on Linux.
  The non-Linux files (`kernel_other.go`, `kernel_other_test.go`, `proc_windows.go`) were not built or run on macOS or Windows.
- The change reaches past `costkit`:
  every test binary that links it now locks its main goroutine to the main thread and becomes a subreaper,
  `testcost.Counts` gains a field that changes the shape of the cost line, `package-baselines.json` and `lym gate report`'s `package_costs`,
  `gateslot`'s `lowerCounts` runs on every baseline update,
  and every caller of `proc.IsRunning` now runs through `proc.IsZombie`.
- After `Report` the binary stays a subreaper, so an orphan that exits later stays a zombie until the binary exits.
  `stopReaping`'s comment states this.

## Merge danger

**Door:** two-way
**Blast radius:** testcost
