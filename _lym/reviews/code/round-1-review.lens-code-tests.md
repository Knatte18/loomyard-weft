```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviours and the test that pins each:**
1. `afterRun` kills a process that started before `runStart`, keeps the exit code and writes the machine-finding line: pinned by `TestAfterRun_ProcessOfAnEarlierRun` (exit code 0, exact output, process killed), `tmuxkit_integration_linux_test.go:169-209`.
2. A process of this run, including one that starts at the same tick as the binary, still fails the package: partly pinned. `TestAfterRun_LeftoverProcesses` passes `runStart` 0, so `started &lt; 0` is never true. It catches a reversed comparison, but no row runs a real `runStart` against a process that started later or at the same tick.
3. A watchdog is still exempt now that the `switch` replaced the old `continue`: pinned by `TestAfterRun_LeftoverProcesses:131-133`.
4. `procStartTicks` reads field 22, the start time: none. Its only caller in a test feeds its result back as the test's `runStart`, so the expected value comes from the code under test.
5. `Main` reads the binary's own start time and passes it to `afterRun`: none.
6. The grace wait waits only on this run's processes and does not wait out grace for an earlier one: none.
7. A start time that cannot be read counts as this run (`startOK` false gives `earlier` false): none.
8. The existing callers passing `runStart` 0 keep their old behaviour: pinned by `TestAfterRun_ReportsFailedRemovalKeepingTheCode`, `TestCheckSockets` and `TestAfterRun_LeftoverProcesses`. They compile with the new signature and still assert their old outcomes.

**Findings:**

- **MEDIUM, design — `internal/testkit/tmuxkit/tmuxkit.go:137` — No test covers `Main` reading the binary's start time and passing it to `afterRun`.**
  If `Main` passed 0 or the wrong pid's ticks, every leftover would again count as this run's and fail the package, which is the bug the task fixes, and no test would fail. The new test calls `afterRun` directly with a hand-built `runStart`. Evidence: `tmuxkit.go:137,142,154`; `TestAfterRun_ProcessOfAnEarlierRun` at `tmuxkit_integration_linux_test.go:190`.

- **MEDIUM, design — `internal/testkit/tmuxkit/tmuxkit_integration_linux_test.go:184-190` — The test is tautological for `procStartTicks`.**
  The test sets `runStart` to `procStartTicks(pid)+1`, and `leftovers` calls the same function on the same pid. If `procStartTicks` read the wrong field, the test would still pass, as long as the value was steady and readable. Examples: utime, often 0 for `sleep`, or pgrp. No row checks the value against an independent anchor. Two possible anchors:
  - order: a child spawned later reads ticks ≥ the parent's, and ≥ this binary's own ticks;
  - a known field from a fixture stat line, for example a stat file with spaces and `)` in the comm and a known field-22 value.

  Evidence: `proc.go:89-99`, `tmuxkit.go:260-261`, test lines 184-190; `proc_test.go` has only `TestProcProbes_OwnProcess` and no `procStartTicks` row.

- **LOW, design — `internal/testkit/tmuxkit/tmuxkit.go:178-181` — No test covers the grace wait ignoring an earlier run's processes.**
  If the loop condition went back to `len(left) == 0`, `TestAfterRun_ProcessOfAnEarlierRun` would still pass and only wait out its 100ms grace. No test pins that, with earlier and current processes mixed, the wait stops once the current ones are gone. Evidence: test line 190 (grace 100ms, no timing or mixed-process assertion).

- **LOW, design — `internal/testkit/tmuxkit/tmuxkit.go:261` — No test covers the fail-closed rule for a start time that cannot be read, or the equal-ticks boundary.**
  The summary states the fail-closed rule as a design decision (`_lym/landing/summary.md:37`), but `startOK &amp;&amp; started &lt; runStart` has no row for `startOK` false or for `started == runStart`. Changing `&lt;` to `&lt;=` or dropping `startOK` would break no test. Evidence: `tmuxkit.go:260-261`; the only `runStart` values tests pass are 0 and `started+1`.

Tool calls:
- Grepped `proc_test.go` and `testmain_test.go` for `procStartTicks` and the test function names. My context held neither file, and I needed to know whether a direct `procStartTicks` test exists.
