```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and find any unrequested scope or any goal point no change builds.

**Per change:**
- **C1** — `internal/gaterun/child_unix.go`: `limitCoreDumps` and the `coreDumpAbortLimit` constant are added, and `NewShellChild` drops the `ulimit -S -c 0` prelude. Traces to **G1** (core dumps from shells killed in runs).
- **C2** — `internal/gaterun/doc.go:58-62` and `internal/gatecli/doc.go:810-813`, the core-limit doc text. Forced by C1, which made the old prelude text stale.
- **C3** — `internal/gatecli/tierrun_spawn_test.go:278-293, 307-363`, the test reworked to read `/proc/self/limits` and want a soft limit of 1. Forced by C1, because a shell's `ulimit` shows 1 byte as 0 blocks.
- **C4** — `internal/gatecli/report.go`: the `calls` list, `callCounts`, the help text and the file header. Traces to **G2** (per-call test counts in `lym gate report`).
- **C5** — `internal/gatecli/doc.go:950-954`, the doc paragraph on `calls`. Forced by C4.
- **C6** — `internal/gatecli/report_test.go`: the `calls` rows and expectations in `TestGateReport`. Forced by C4.

**Per decision:**
- **G1** — "Find which test or lym path kills a shell with SIGSEGV or SIGABRT, and run test children with core dumps off (`RLIMIT_CORE` 0)." Built by C1, with C2 and C3 following from it.
  - The paths are found: the summary names `exitcode_integration_test.go` and `attempt_integration_test.go`. The fix needs no code change at those sites, since their shells inherit the gate's limit.
  - The diff sets 1 byte rather than the idea's literal 0. Commit `4b0d902b7` gives a measured kernel reason: a limit of 0 is not enforced for a `core_pattern` pipe.
  - That reason serves the entry's stated aim ("so a deliberate kill leaves no core for the desktop's crash handler to process"), and the idea's value is a means to that aim, not the aim itself. The handler's live `prlimit --core=1` check confirmed no dump was recorded on this machine's systemd-coredump pipe. This is no scope deviation.
- **G2** — "Record each gate call's test counts where `lym gate report` reads them, so a landed run's counts survive its worktree." Built by C4, with C5 and C6 following from it.
  - The counts were already written to `RunRecord.Discovered`/`Passed`/`Failed`/`Skipped` (`internal/gateslot/runlog.go:119-122`, set at `internal/gatecli/tierrun.go:467`). Pytest/JUnit counters feed them too (`internal/gatecli/junitcounter.go:79`).
  - Those records live in the hub's Bolt gate directory (`report.go` `runLogDirOf`), so the only missing piece was reading them per call, which C4 adds.
- **Added after Discussion entries:** the record has none.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and both goal points are built. Whether the summed per-call counts are correct is outside this lens; the code-correctness lens and the handler cover it.

Tool calls: none. No throwaway repositories were created.
