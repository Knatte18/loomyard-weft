---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/tierrun_spawn_test.go#TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff
    summary: The parallel test lowers the shared test process's soft core limit to 0, so TestExitCodeOf's parallel `sh -c 'kill -SEGV $$'` and `kill -ABRT $$` shells, started straight from this process, can inherit 0 and wake systemd-coredump and the crash handler again; the doc's claim that no test relies on that limit is false.
    fix: "In internal/gatecli/tierrun_spawn_test.go, remove the top-level t.Parallel() call of TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff and say in its doc comment that it runs alone because it lowers the process-wide soft core limit, which TestExitCodeOf's crashing shells inherit. Go resumes paused parallel top-level tests only after every sequential top-level test has finished, so no other test spawns while the limit is 0. Register a t.Cleanup right after the Setrlimit(0) call that restores the soft limit read into coreLimit, so the process leaves the test at the limit it entered with. Replace the doc sentence 'it touches no other test's state, since no test relies on that limit' with that reason. The subtests may stay parallel among themselves. Unverified: that every row still fails with limitCoreDumps removed from NewShellChild. Check that by deleting the call locally and running the test through lym gate test."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/report.go#runReport
    summary: A call's counts add up both records of a rerun tier, the first attempt that judged no code (runner crash, resource shortage, memory pressure, or a farm attempt followed by a local rerun) and its rerun, so the call's discovered and passed counts double and its failed count includes the discarded attempt's failures.
    fix: "In runReport, before the loop that fills calls, collect the set of (CallID, Tier) pairs of kept records with Rerun set that are neither abandoned, no-verdict nor build. gateslot.RunRecord has Tier and Rerun, and both retryTier (internal/gatecli/tierrun.go) and rerunAfterFarm (internal/gatecli/farmroute.go) set Rerun on the rerun's record. In the call block, skip a record without Rerun whose (CallID, Tier) is in that set, so a rerun tier counts its rerun only. Rows' tier-run totals stay as they are. Add one record pair to TestGateReport's table: a first attempt with RunnerCrash and counts, plus a Rerun record of the same call and tier. Assert that the call holds the rerun's counts alone. Update the runReport doc, the report help text and internal/gatecli/doc.go to say that a tier's rerun replaces the first attempt in its call's counts."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun_spawn_test.go#TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff
    summary: The limit is process-wide, so the TheBuildsShell row passes whenever any other row or test has already called NewShellChild; a build path that started its shell without NewShellChild would go unnoticed.
    fix: "In the test, make the rows sequential, with no t.Parallel in the subtests. Before each row's tt.run, set the test process's soft core limit back to 0 with syscall.Setrlimit, so each row sees 1 only when its own spawn path set it. This builds on F1's non-parallel top-level test. Update the doc sentence on the lowered limit to say it is reset before every row. Unverified: the rows' run time when sequential. Each waits for its nice value, which takes moments, not the 1-minute timeout."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:952
    summary: The doc says the run records live in the hub's gate run directory with no qualifier, but outside a hub runLogDirOf keeps them in the worktree's own wait directory, where they do not outlive the worktree.
    fix: "In internal/gatecli/doc.go, change the line 'The run records live in the hub's gate run directory, so a landed task's counts outlive its worktree.' to 'Inside a hub the run records live in the hub's gate run directory, so a landed task's counts outlive its worktree.'"
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:810
    summary: The package doc says every shell starts under a 1-byte soft core limit and leaves no dump, but under a hard limit of 0 limitCoreDumps leaves the soft limit at 0, at which a piped dump still runs its helper.
    fix: "In internal/gatecli/doc.go, change 'On Unix every shell starts under a soft core file size limit of 1 byte, which `internal/gaterun` sets.' to 'On Unix every shell starts under a soft core file size limit of 1 byte, or the hard limit when that is lower, which `internal/gaterun` sets.'"
---

### [MEDIUM] Parallel spawn test lowers the shared core limit to 0 and can bring back the dash dumps

**Location:** `internal/gatecli/tierrun_spawn_test.go:310`, against `internal/gatecli/exitcode_integration_test.go:31-38`

**Issue:** `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` calls `t.Parallel()` and then sets the test process's soft `RLIMIT_CORE` to 0.
`TestExitCodeOf` is in the same package and tier 1 and is also parallel.
It runs `exec.Command("sh", "-c", "kill -SEGV $$")` and `kill -ABRT $$` straight from the test process, not through `NewShellChild`.
Under a gate run the test process inherits 1 byte from the tier shell, which keeps those shells from dumping.
A shell forked after line 310, and before one of this test's rows reaches `NewShellChild`, inherits 0 instead.
That wait can be long, since the rows are parallel and queue for slots.
This machine's `core_pattern` pipes to `systemd-coredump`, so such a shell is again a dash SEGV/ABRT pair that wakes the crash handler, the symptom the board entry reports.
The test's doc claim "it touches no other test's state, since no test relies on that limit" is false.
Three lenses and the handler found this on their own.

### [MEDIUM] A call's test counts double over a tier's rerun

**Location:** `internal/gatecli/report.go:279-291`

**Issue:** The call block adds every kept record of a call that counts as a tier run.
In two paths one call writes two such records for one tier.
`retryTier` writes the first attempt's record through `recordFirst` (`internal/gatecli/tierrun.go:703`) and then the rerun's, marked `Rerun`.
The farm fallback writes the farm attempt's record (`internal/gatecli/farmroute.go:430`) and then `rerunAfterFarm`'s local one, marked `Rerun`.
`farmroute_integration_linux_test.go:222` expects the records "failed", "passed", "failed" for one call.
The first attempt judged no code, per the `Rerun` field's own doc in `internal/gateslot/runlog.go`.
Its counts still land in the call, so a call that passed on its rerun reports the tier's tests twice and a failed count above zero.
The entry asks for the call's test counts, and these sums are not them.

### [LOW] No row proves its own spawn path set the limit

**Location:** `internal/gatecli/tierrun_spawn_test.go:342-364`

**Issue:** The soft limit is process-wide, and each row's and each other gatecli test's `NewShellChild` raises it to 1.
So `TheBuildsShell` passes once anything else has called `NewShellChild`, even if `runBuild` stopped using it.
The old prelude assertion was per command and caught that; its removal is no loosened check, since the prelude is gone.
The new check proves less per row than its doc says.

### [LOW] The calls doc drops the hub qualifier

**Location:** `internal/gatecli/doc.go:952`

**Issue:** `runLogDirOf` returns the Bolt checkout's gate directory only inside a hub.
Outside a hub it returns the worktree's own wait directory, so the unqualified sentence overstates where the counts survive.

### [NIT] The package doc omits the hard-limit-0 case

**Location:** `internal/gatecli/doc.go:810`

**Issue:** `limitCoreDumps` sets the soft limit to `min(1, hard)`.
Under a hard limit of 0 the shell starts at 0, which a piped `core_pattern` ignores.
`child_unix.go` states that case and the package doc does not.

## Rejected

- Removing the command-line assertion from the spawn test is not a loosened check: the prelude it asserted is gone, and the core-limit assertion covers the behaviour.
- Setting 1 byte rather than the entry's literal `RLIMIT_CORE` 0 is no scope deviation. The commit's `Root-Cause:` trailer gives the kernel reason. A live `prlimit --core=1:unlimited sh -c 'kill -SEGV $$'` on this machine's `|/usr/lib/systemd/systemd-coredump` pipe exited 139 and added no `coredumpctl` entry.
- `limitCoreDumps` called concurrently from parallel tiers is sound: every call writes the same soft value and keeps the hard one. On the farm the seccomp filter skips the call and returns success.
- Merge danger `two-way` with blast radius `gate` holds. The diff adds a key to a report envelope no other binary reads, and it changes a process limit of the gate verb. It changes no record or board format, no config meaning and no data.
- Pytest and farm calls get counts: `junitcounter.go` feeds the same record fields, and farm attempts write them through the same report path. A toolchain-crash attempt zeroes its counts and carries no verdict.
