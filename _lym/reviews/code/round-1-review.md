---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxkit/proc_test.go#TestProcProbes_OwnProcess
    summary: procStartTicks is checked only tautologically; the new test derives runStart from procStartTicks itself, so a wrong stat field passes, and Main's own read of the binary's start time is pinned by nothing
    fix: "In internal/testkit/tmuxkit/proc_test.go (package tmuxkit), extend TestProcProbes_OwnProcess, or add one test beside it, with independent anchors. First, procStartTicks(os.Getpid()) answers ok and a nonzero value. Second, a child started after that read (exec.Command(\"sleep\", \"60\"), killed in t.Cleanup) answers ticks >= the binary's own. Third, the binary's ticks are at most the current uptime in ticks, read from /proc/uptime times 100 (USER_HZ). The anchors cover the field index and the Main-side read of os.Getpid(), which is what Main passes as runStart. Unverified: that the uptime anchor needs a tick of slack on every kernel; a fixture stat line with a known field-22 value fed through a parse helper is the alternative if the fixer prefers no live anchor."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/testkit/tmuxkit/tmuxkit.go#leftovers
    summary: an earlier run's surviving server, pane shell or watchdog that forks a child after this binary started gets that child counted as this run's, so the package still fails for a process it never started
    fix: "In leftovers, after the scan, mark earlier every found process whose parent pid (ProcPPID) is a found process already marked earlier, repeating until no mark changes, so the mark passes down the earlier run's own tree. A process of this run descends from the test binary, which is never in the found set, so it never inherits the mark. Add a row to TestAfterRun_ProcessOfAnEarlierRun's file that starts sh -c 'sleep 60 & wait' in dir and passes a runStart between the shell's start and the child's, wanting code 0 and both pids named as machine findings. Update the afterRun and leftover doc comments to say a descendant of an earlier process counts as earlier."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxkit/tmuxkit_integration_linux_test.go#TestAfterRun_ProcessOfAnEarlierRun
    summary: the equal-ticks boundary and the grace wait that skips an earlier run's processes have no row; changing < to <= or restoring len(left) == 0 in the loop breaks no test
    fix: "In TestAfterRun_ProcessOfAnEarlierRun, pass a grace of 30*time.Second in place of 100*time.Millisecond and assert afterRun returns in under 10 seconds, which fails if the loop waits on the earlier process. Add a second case, table-driven with the first, that passes runStart equal to the process's own started value and wants code 1 and the \"left running by the package\" line. Unverified: that the equal-ticks case still sees one tick for both reads, which holds since it reuses the same started value."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:16
    summary: "the change description states as fact that the reedcli processes came from a killed earlier binary, with no evidence of a kill, while the board entry's first step asks to find which run left them"
    fix: "In _lym/landing/summary.md, replace the sentence opening \"The `reedcli` processes in the report came from such a binary\" with one stating that the report's evidence fits this mechanism (every cwd marked (deleted), reedcli passing in the same gate run) and that the run itself could not be identified from what the report kept. Keep the sentence that says which earlier run was killed is not recorded."
---

### [MEDIUM] procStartTicks has no independent check

**Location:** `internal/testkit/tmuxkit/proc_test.go#TestProcProbes_OwnProcess`
**Issue:** `TestAfterRun_ProcessOfAnEarlierRun` sets `runStart` to `procStartTicks(pid)+1` (`tmuxkit_integration_linux_test.go:184-190`), and `leftovers` reads the same function on the same pid (`tmuxkit.go:260-261`).
Any stable field read in place of field 22 passes the test while the production comparison means nothing.
`Main`'s read of `os.Getpid()` at `tmuxkit.go:137` is covered by no test either; a run start of 0 there would restore the old bug silently.

### [LOW] An earlier process's late child counts as this run's

**Location:** `internal/testkit/tmuxkit/tmuxkit.go#leftovers`
**Issue:** The mark is per process start time only (`tmuxkit.go:261`).
A child forked by an earlier run's pane shell or server after this binary started inherits a cwd under the reused path, starts after `runStart`, and fails the package (`tmuxkit.go:190-193`).
The reported processes were idle `bash` and `tmux`, so the reported case is covered; a still-forking earlier process is not.

### [LOW] Boundary and grace-wait behaviour unpinned

**Location:** `internal/testkit/tmuxkit/tmuxkit_integration_linux_test.go#TestAfterRun_ProcessOfAnEarlierRun`
**Issue:** The only `runStart` values tests pass are 0 and `started+1`.
The `<` comparison and the `slices.ContainsFunc(left, ofThisRun)` loop condition (`tmuxkit.go:181`) can each regress with every test green.
The unreadable-start-time branch is left without a row, since no stand-in can make one `/proc/<pid>/stat` unreadable.

### [LOW] The change description overstates the cause it found

**Location:** `_lym/landing/summary.md:16`
**Issue:** The board entry's first step is to find which run left the processes.
The description asserts they "came from such a binary of an earlier run" and two lines later says the run is not recorded anywhere; nothing in the report shows a killed binary.
The mechanism is plausible and the code fix does not depend on it, so the fix is to the wording.

## Rejected

- Visibility of the machine finding on a passing package: the line goes to stderr exactly as `gitentry.go`'s machine findings do (`gitentry.go:165-175`); the diff follows the existing precedent and changes no reporting path.
- Merge danger `two-way` / `testkit`: the diff changes test-support code only, no record format, config meaning or outward push.
- Root-Cause trailer: it names the path-only match, which the diff replaces with the start-time test; it names the defect, not a symptom.
