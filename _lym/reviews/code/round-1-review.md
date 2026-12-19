---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: cmd/testtiming/redundancy.go#runRedundancyCapped
    origin: lens:code-correctness
    summary: A kill at the cap of a process inside the capped tree, not the capped process itself, is not reported, and when the killed process is the timing go test run the capped run splices a report with lost sections and both processes exit 0
    fix: "Two changes. (1) In cmd/testtiming/redundancy.go#runPackageTimings, treat an *exec.ExitError whose ProcessState shows the go test run ended on a signal (exitErr.ProcessState.Sys().(syscall.WaitStatus).Signaled(), or ExitCode() == -1) as an error, returned as fmt.Errorf(\"go test: %w\", err), so the capped run writes no report from partial timings; keep returning nil for an ordinary non-zero exit. (2) Report a kill anywhere in the capped tree: internal/proc/memorycap.go#RunMemoryCapped discards the treeKilled that runMemoryCappedPlatform already returns (memorycap.go:36). Make RunMemoryCapped return it as well, as (killed, treeKilled bool, err error), update the one other caller internal/testcover/runner.go:232 (runTestBinary) to ignore it, and extend RunMemoryCapped's doc comment with the treeKilled sentence RunScopedVia's carries. In runRedundancyCapped, log treeKilled beside killed and, when treeKilled is true and killed is false, return an error that names a process of the measurement killed at its memory cap of 8192 MiB, ahead of the exit-code branch. Then correct _lym/landing/summary.md line 15 to say what happens in each case: the capped process killed, no report; a process it started killed, reported as a cap kill, with the report written or not as the capped run's own error decides."
  - id: F2
    severity: MEDIUM
    class: decision
    location: cmd/testtiming/redundancy.go#runRedundancyCapped
    origin: lens:code-scope
    summary: "Goal item 2 asks that the cap hold on any machine, a farm host included; on a host whose user manager cannot cap a scope the cap is an 8 GiB RLIMIT_DATA on each process, which bounds neither the measurement's tree nor its swap use and kills nothing"
    fix: "Ruling needed from the run's parent on two choices. (a) Accept the per-process data-segment limit as Goal item 2's cap on a scopeless host; the code stays as it is, and F3's wording fix states the weaker bound. (b) Build a tree-wide cap for a scopeless host; internal/proc has none today (memorycap.go#MemoryCapCoversTree reports false there, and memorycap_linux.go#runDataLimited limits each process alone), so this needs a new means in internal/proc, such as a cgroup the process can create without the user manager, which this review did not verify exists on a farm host."
  - id: F3
    severity: MEDIUM
    class: consistency
    location: cmd/testtiming/main.go:75
    origin: handler
    summary: The package doc, the redundancyRunMemory comment and the change description claim more than the scopeless fallback does
    fix: "In cmd/testtiming/main.go:75-78, say that on a scope host the process tree runs under one cap with no swap and a runaway is killed inside it, and that elsewhere each process's data segment is limited to the cap, so an allocation past it fails in that process and the tree as a whole, and its swap use, stay unbounded. In cmd/testtiming/redundancy.go:40 (redundancyRunMemory's comment), qualify the last sentence: each test run alone gets a capped scope of its own outside this cap on a scope host, and a lower data-segment limit of its own elsewhere. In _lym/landing/summary.md, replace \"so both caps hold on any machine that runs the measurement\" (line 14) with the same two-case statement."
  - id: F4
    severity: MEDIUM
    class: design
    location: cmd/testtiming/redundancy.go#runRedundancyCapped
    origin: lens:code-correctness
    summary: A SIGTERM, SIGHUP or SIGKILL of the outer process alone leaves the capped measurement running orphaned, holding the machine-wide lock and its gate slot, where before the change ending the one process freed both
    fix: "In runRedundancyCapped, forward SIGINT, SIGTERM and SIGHUP the outer process receives to the capped child and keep waiting for it: register them with os/signal's signal.Notify before proc.RunMemoryCapped and stop with signal.Stop after it; RunMemoryCapped starts cmd itself, so the forwarding goroutine must read cmd.Process only once it is non-nil, which needs a start hook RunMemoryCapped does not offer, so either use proc.RunScopedVia-style start injection (add a StartFunc variant of RunMemoryCapped in internal/proc) or forward to the outer's own process group. For the SIGKILL case, set SysProcAttr.Pdeathsig to SIGKILL on Linux in a _linux.go file of cmd/testtiming; unverified: that Pdeathsig survives systemd-run's exec chain into the scope's shell and testtiming, and Go's per-thread Pdeathsig caveat for a parent that waits from another thread."
  - id: F5
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:38
    origin: handler
    summary: "The Check by hand step says the capped run's scope stays under 8 GiB, which /usr/bin/time -v cannot show: its Maximum resident set size is the largest single waited-for process's peak, not the scope's total"
    fix: "In _lym/landing/summary.md line 38, state that the figure is the largest single process's peak resident set, before and after alike, and drop the sentence's claim that the step shows the scope staying under 8 GiB; keep \"a run that would exceed the cap is killed and reported\" only once F1 makes it hold for a process the capped run starts."
  - id: F6
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md
    origin: handler
    summary: The change edits cmd/lym's spawn allowlist, whose tier0 test TestSpawnObservability_ProductionSpawnsAreLogged no passing verify call ran, and the change description does not name it as unrun
    fix: "Add to _lym/landing/summary.md an account of what was not run that names TestSpawnObservability_ProductionSpawnsAreLogged and the call that runs it: lym gate test --tier 0 ./cmd/lym -- -run '^(TestSpawnObservability_ProductionSpawnsAreLogged)$'."
  - id: F7
    severity: LOW
    class: design
    location: cmd/testtiming/redundancy.go:237
    origin: lens:code-correctness
    summary: "A capped run that ends on a signal other than SIGKILL is reported as \"exited with -1\""
    fix: "In runRedundancyCapped's *exec.ExitError branch, render exitErr.ProcessState.String() (which reads \"exit status N\" or \"signal: terminated\") in place of exitErr.ExitCode(), as in fmt.Errorf(\"the redundancy measurement under its memory cap ended with %s\", exitErr.ProcessState)."
---

### [BLOCKING] A kill inside the capped tree is not reported, and can corrupt the tracked report

**Location:** `cmd/testtiming/redundancy.go#runRedundancyCapped`, with `runPackageTimings` at `cmd/testtiming/redundancy.go:471-473`

**Issue:** On a scope host the kernel's OOM killer picks the largest process in the scope, which may be a process the capped run started rather than the capped run itself.
`proc.RunMemoryCapped` returns only `killed` (`internal/proc/memorycap.go:36`): `killed` is set only when the command's own process ended on SIGKILL (`memorycap_linux.go:307`).
For a child killed at the cap, `runMemoryCapped` kills what is left in the scope and returns `killed=false` with the command's own error (`memorycap_linux.go:308-315`).
When the killed child is the timing `go test -json` run, `runPackageTimings` ignores its `*exec.ExitError` and returns partial timings.
Each target with no timing is then measured as `noTests` (`redundancy.go:332-333`), and `spliceReport` deletes its section (`splice.go:73-76`).
The capped run exits 0, and so does the outer process: the tracked report loses sections with no error.
When the killed child is a coverage `go build`, the package gets an error section and the outer prints only "exited with 1", with nothing naming the cap.
The change description's "When the capped run is killed, as at its cap, the outer process reports it and exits 1, and no report is written" holds only for a kill of the capped process itself.
The swallowed signal exit in `runPackageTimings` predates the change, but the cap this change adds is what now kills that run.

### [MEDIUM] Goal item 2's cap is per-process on a scopeless host

**Location:** `cmd/testtiming/redundancy.go#runRedundancyCapped`

**Issue:** Without a scope, `runMemoryCapped` falls to `runDataLimited` (`memorycap_linux.go:258-259, 391-406`), which sets `RLIMIT_DATA` of 8 GiB on the capped process, and every descendant inherits it as its own limit.
The go builds' compile processes, the timing run's test binaries and the capped process can each hold up to 8 GiB, swap included, and an allocation past the limit fails instead of killing.
`proc.MemoryCapCoversTree` documents this state, saying "the cap limits each process alone".
The board entry asks for the cap to hold on a farm host as on Neve, so a runaway is killed inside its cap instead of pushing into swap.
On a scopeless host, the per-process limit stops one process from growing past 8 GiB, but it does not keep the measurement out of swap.
Whether that suffices is the parent's call, since a tree cap there needs a means `internal/proc` does not have.

### [MEDIUM] The docs and change description claim more than the fallback does

**Location:** `cmd/testtiming/main.go:75`

**Issue:** `main.go:75-76` says the measurement's "process tree under a memory cap with no swap, so a runaway is killed inside its cap instead of pushing the machine into swap".
Lines 77-78 then name the data-segment limit elsewhere without saying that it bounds no tree, no swap, and kills nothing.
`redundancyRunMemory`'s comment says "Each test the measurement runs alone runs in a capped scope of its own, outside this cap".
On a scopeless host, the test binary instead runs under a lower data-segment limit, set by prlimit on a process that already inherits the 8 GiB one.
`_lym/landing/summary.md:14` says "so both caps hold on any machine that runs the measurement".

### [MEDIUM] Ending the outer process alone orphans the measurement

**Location:** `cmd/testtiming/redundancy.go#runRedundancyCapped`

**Issue:** The capped child is a plain `exec.Command` that forwards no signal and is not tied to its parent.
A terminal Ctrl-C still reaches both processes, since they share the foreground process group.
A SIGTERM, SIGHUP or SIGKILL sent to the outer process alone, for example by a supervisor or a closed pane, ends only the waiter, in the scope and the fallback path alike.
The capped run keeps the machine-wide lock (`holdRedundancyLock`) and the gate slot, writes the report and writes to the dead terminal.
Nothing reports how it ends, and a second measurement waits on the lock meanwhile.
Before the change, ending the one process released the flock at once.

### [LOW] The Check by hand step cannot show the scope's total

**Location:** `_lym/landing/summary.md:38`

**Issue:** The command is right and its flags exist: `-redundancy`, `-tags` and `-pkg` are in `main.go:149-155`.
`/usr/bin/time -v` reports the largest peak resident set among the processes it waited for, directly or through descendants.
Before the change, that is the testtiming process, and after it, the capped restart, which stays a waited descendant through systemd-run's exec chain.
So the two figures compare like with like.
But the step's "the capped run's scope stays under 8 GiB" is a sum over the scope, which this step does not observe.

### [LOW] The spawn allowlist test change is not named as unrun

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric's changed-tests list names `TestSpawnObservability_ProductionSpawnsAreLogged` in `cmd/lym` as a changed tier0 test that no passing verify call ran.
The change description says nothing about it.

### [LOW] A signal exit prints as exit code -1

**Location:** `cmd/testtiming/redundancy.go:237`

**Issue:** For a child ended by a signal other than SIGKILL, `exitErr.ExitCode()` is -1.
The message then reads "exited with -1", which hides the signal.

## Rejected

- Affected-set NIT on `main.go:81` "the parent's memory": the capped restart is still the parent of the test runs that line describes, so the wording stays true.
- Affected-set NIT on `proc.ReapInheritedChildren`: `PATTERN-child-processes` asks it of a process that re-execs itself, and testtiming does not; the inherited holder zombie is the same for every command `proc.RunMemoryCapped` runs, so it is no defect of this diff.
- Correctness F2 (a cap kill of a `go build`, or a fallback allocation failure, reported as a plain exit): this is the same dropped `treeKilled` as F1, and F1's fix covers it. Plain exit reporting on the fallback is what that host's cap does, and F3 states it.
- Sizing of `redundancyRunMemory` at 8 GiB: the change description's comparison holds, since the agent pane cap is 8192 MiB (`internal/reedengine/panememory.go:17`). Nothing pins the comment's "several GiB" for the builds and the timing run, but the comment quotes no measurement, so no figure is stale.
- Per-test scopes outside the 8 GiB cap on a scope host: each `RunMemoryCapped` from the capped run starts its own `systemd-run --user --scope`, a sibling unit of the user manager and no child cgroup of the outer scope, so the claim holds there.
- Test coverage of `runRedundancyCapped`'s kill and exit branches: `TestCappedRedundancyCommand` is admitted, because the change description names it and the area it covers. A test of the kill reporting would need a real scope kill, with no cheap seam in the package. F1's fix guards the report through `runPackageTimings`' error, which the gate's flows reach, so no separate test finding is raised.
