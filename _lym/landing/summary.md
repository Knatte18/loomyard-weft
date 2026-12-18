# Count I/O, page faults and context switches per test package

CPU time, the one machine-dependent figure in a test package's cost, rises with the machine's load.
This change adds counts the kernel keeps, which need no root and hardly move with load,
so a later change can hold packages to baselines that compare across loads and machines.

## What changes

- `internal/testcost`: `Counts` gains `Kernel *KernelCounts`, serialized as `kernel` in the `lym test cost:` line.
  It holds `rchar`, `wchar`, `syscr` and `syscw` from `/proc/self/io`, as read and write bytes and calls,
  and minor and major page faults and voluntary and involuntary context switches from `getrusage(RUSAGE_CHILDREN)`.
  It is nil where the binary could not read them, as off Linux.
  `KernelCounts.Add` sums two packages' binaries, and `KernelCounts.Lower` keeps the lower of each count.
- `internal/testkit/costkit` reads the counts on Linux (`kernel_linux.go`; `kernel_other.go` reads none).
  `DiscountBuild` also takes a build's page faults and context switches off the run's.
  A build's I/O stays in, since the kernel keeps no reaped child's I/O apart.
- On Linux, `Start` makes the test binary a child subreaper (`PR_SET_CHILD_SUBREAPER`),
  so a daemon such as a tmux server is reparented to the binary and its figures join the binary's once it is reaped.
- `internal/gateslot`: a baseline keeps the lowest of each kernel count.
  A baseline recorded before this change has no kernel counts and takes the first ones measured,
  so an old record never pins them at zero.
  `package-baselines.json` and `lym gate report`'s `package_costs` carry the counts through the existing structs.
- The ratchet judges no kernel count: they are recorded and reported only.

## Design decisions

- **Which children the reaper takes.**
  Reaping an adopted orphan must never take a child some test or kit started from that child's own `Wait`:
  os/exec would then return ECHILD.
  The kernel hands an orphan to the subreaper's first live thread, the main thread.
  `costkit` locks the main goroutine to the main thread in `init`, so no other goroutine forks from it.
  `testing` runs every test on a goroutine of its own, so while the kit measures,
  the main thread's only children are adopted orphans.
  On each SIGCHLD the kit reaps the main thread's exited children, and nothing else.
  Reaping stops at `Report`, since `tmuxkit.Main`'s sweep then starts children from the main goroutine.
  A first design reaped every exited child that no pidfd of the binary named.
  It failed `internal/reedengine`'s `TestDown_ForceKillsHangupImmunePaneChildren`:
  `proc.IsAlive` calls `os.FindProcess`, which opens a pidfd, so an orphan a test polled stayed a zombie and read as alive.
  The test passes with the main-thread rule, and the kit's own test holds an `os.FindProcess` handle on its orphan.
- **Where the binary is no subreaper.**
  Where the kernel lists no thread's children, a pass cannot find the exited orphans.
  The binary then stays no subreaper, and an orphan goes to whichever process adopts it, as before.
- **The child-process rule.** `pattern/PATTERN-child-processes.md` says no lym process is a child subreaper.
  The test binary is no lym process, and the background now states this one exception and its bound.
  `PATTERN-test-isolation` and `PATTERN-test-speed` state the subreaper and the new counts.
- **Not gated yet.**
  The counts are recorded and reported until their spread is known.
  The spread is now measured, and gating is left to a later change.

## Spread measurement

`docs/research/speed/kernel-count-spread-2026-12-18.md` reports ten tier2 runs of `internal/reedengine` on one machine,
all on the final reaper code, under varying load.
The package starts 44 tmux servers, which only the subreaper counts.
All ten passed; two earlier runs on the first reaper design are not among them, and one of those failed as described above.

| count | coefficient of variation | largest over smallest |
|---|---|---|
| CPU seconds | 8.5 % | 1.285 |
| minor faults | 0.2 % | 1.005 |
| write calls | 0.3 % | 1.010 |
| read bytes | 0.8 % | 1.023 |
| read calls | 1.9 % | 1.056 |
| voluntary switches | 1.7 % | 1.055 |
| write bytes | 2.7 % | 1.084 |
| major faults | 28.1 % | 2.233 |
| involuntary switches | 31.9 % | 2.661 |

Six of the eight counts move far less than CPU time does.
Involuntary switches and major faults move with load and should stay unjudged.

## Tests

- `internal/testkit/costkit`: `TestMeasurement` checks the kernel counts before its `Report`, since reaping stops there.
  On Linux it starts a child and leaves it unwaited until it is a zombie.
  It then makes the binary adopt an orphan that copies 8 MiB with `dd`, holding an `os.FindProcess` handle on it.
  The check asserts the read and written bytes and the page faults rise by the orphan's,
  and that the unwaited child's late `Wait` still succeeds.
  Off Linux it asserts the kit reports no kernel counts.
- `internal/gateslot`: `TestPackageBaselines` gains a subtest for how kernel counts follow a baseline down:
  one without them takes the first measured, each count lowers on its own, and a measurement without them keeps the baseline's.

## Merge danger

**Door:** two-way
**Blast radius:** tests

A wrong reaper takes a child from its `Wait` or leaves an orphan unreaped, failing test packages across the repository;
production code does not import `costkit`.
The new `kernel` key in `package-baselines.json` and the run records is read tolerantly by older binaries, which drop it.
