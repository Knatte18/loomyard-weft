---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/testcost/testcost.go#KernelCounts
    summary: The KernelCounts doc and the costkit package doc say the kernel counts hardly rise with load, which the diff's own study disproves for major faults and involuntary switches.
    fix: "In internal/testcost/testcost.go, replace the KernelCounts doc's second sentence with one that holds for all eight fields, such as `They need no root.`, or name the counts that hold steady (read and write bytes and calls, minor faults, voluntary switches) and say major faults and involuntary switches move with load. In internal/testkit/costkit/costkit.go's package doc, change `On Linux it also adds the counts the kernel keeps, which hardly rise with the machine's load:` to drop the clause `which hardly rise with the machine's load`, or narrow it the same way. Ground: docs/research/speed/kernel-count-spread-2026-12-18.md, section Reading, gives involuntary switches a ratio of 2.661 and major faults 2.233 against CPU time's 1.285."
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-isolation.md:100
    summary: The new PATTERN-test-isolation sentence says a daemon is reaped by the binary once it exits for the binary's whole life, but the kit stops reaping at Report, so a daemon the sweep kills stays a zombie until the binary exits.
    fix: "In pattern/PATTERN-test-isolation.md, replace the two added lines with wording bound to the measurement, such as: `On Linux a binary that counts its git calls is also a child subreaper, so a daemon a test starts is reaped by the binary when it exits before the cost line is printed, rather than by init.` This matches stopReaping's doc in internal/testkit/costkit/kernel_linux.go and the bound PATTERN-child-processes.md's added text states."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: internal/testkit/costkit/kernel_linux.go#processState
    summary: processState and the test's awaitZombie parse the /proc/<pid>/stat state letter again, a parse internal/proc already owns through statFieldsAfterName.
    fix: "In internal/proc/proc_linux.go, add an exported one-pid read built on statFieldsAfterName, such as `IsZombie(pid int) bool` returning fields[0] == \"Z\" when the read succeeds. In internal/testkit/costkit/kernel_linux.go, call it in reapAdoptedOrphans in place of processState(pid) != zombieState, and delete processState, statFile and zombieState (keep procDir, which mainThreadChildren uses). In internal/testkit/costkit/kernel_linux_test.go, have awaitZombie poll proc.IsZombie(pid) in place of its own stat parse. internal/proc's dependency list holds no testkit package, so costkit may import it. Unverified: whether internal/proc has a non-Linux file that must declare the same function for its other builds; kernel_linux.go and kernel_linux_test.go build on Linux only, so a Linux-only declaration suffices for them."
    origin: lens:code-affected-set
---

The diff makes the change the board entry under `## Goal` asks for.
On Linux, costkit reads `rchar`, `wchar`, `syscr` and `syscw` from `/proc/self/io` and the six `getrusage(RUSAGE_CHILDREN)` counts.
It sets `PR_SET_CHILD_SUBREAPER` once, under a `sync.Once`.
Off Linux it reports nil through a build variant with the same unexported API.
The counts reach the cost line, `package-baselines.json` and `package_costs` through the existing structs, and `costCounts` leaves them ungated.
An old baseline without `kernel` decodes as nil and takes the first measurement, and the new `baseline_test.go` subtest pins that, the per-count lowering and a nil measurement.
I recomputed the study's spread table from its rows: every mean, coefficient of variation and ratio matches, and so do the commit message's 1.084 and 1.285.
The reaper's main-thread rule holds against the other `LockOSThread` sites (`internal/proc/tied_linux.go`, `internal/verifyrun/run.go`), which wait for their child before they unlock.
It also holds against `tmuxkit.Main`, whose main goroutine forks nothing between `Start` and `Report`.
The Linux test cannot pass without the orphan being reaped: the 8 MiB `dd` copy is far beyond what the binary's own polling reads, and the late child's `Wait` fails if the kit takes it.

### [LOW] Kernel counts described as load-steady
**Location:** `internal/testcost/testcost.go#KernelCounts`, and `internal/testkit/costkit/costkit.go`'s package doc
**Issue:** both docs say the kernel counts hardly rise with the machine's load.
The diff's own study finds that involuntary switches (2.661) and major faults (2.233) spread wider than CPU time (1.285).

### [LOW] Test-isolation background overstates the reaping period
**Location:** `pattern/PATTERN-test-isolation.md:100`
**Issue:** the background says the binary reaps a daemon once it exits, for the length of the binary's life.
`stopReaping` ends reaping at `Report`, and `tmuxkit.Main`'s sweep then kills the servers, which stay zombies until the binary exits.

### [LOW] Second parser of the /proc stat state letter
**Location:** `internal/testkit/costkit/kernel_linux.go#processState`
**Issue:** `processState` and `awaitZombie` in `kernel_linux_test.go` each parse `/proc/<pid>/stat` after the last `)`.
`internal/proc`'s `statFieldsAfterName` and `StatEntry.Zombie` already do that parse.
`/proc/<pid>/stat` is not on PATTERN-sole-parsers' list, so this is no constraint breach.

## Rejected

- Merge danger `two-way` against the new `kernel` key: the key is additive and omitempty, older binaries drop it on read, and a revert leaves records that both builds read, so the door is two-way in fact.
- Research preamble `commit: b98aee88a` is a branch commit rather than a `main` commit: the study ran on code that no `main` commit holds, the preamble is present with every field, and the named commit is the one the measurement ran on.
- Zombies left after `Report` tripping `afterRun`'s leftover check: `leftovers` skips a process whose argv cannot be read, which a zombie's cannot, and the ten reported tier2 runs of `internal/reedengine` passed.
