# Give a killed fixture process its own bound to disappear

`waitForFixtureProcessesToExit`, the cleanup of `internal/loomcli`'s smoke fixtures, used its `patience` for two waits:
how long a process may run on before it is killed, and how long a killed process has to disappear.
`TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` passes 100 ms to keep the first wait short,
so the second was 100 ms too.
A loaded machine can take longer than that to remove a killed process, and the test failed once that way.

After a kill at or past the deadline, the cleanup now waits up to `fixtureProcessPatience`, 10 s, whatever patience the caller passes.
Every other caller already passes that value, so only this test's row changes.
The cleanup still returns as soon as the processes are gone.

## Design decisions

- The second bound is the existing constant, not a new parameter, since no caller needs another value.
- No test is added.
  The defect sits in a test helper, and it shows only when the system is slow to remove a killed process,
  which a test cannot bring about reliably.
- The failure was not reproduced: the cause is read from the code, and the test passed when run once before the fix.

## Merge danger

**Door:** two-way
**Blast radius:** tests
