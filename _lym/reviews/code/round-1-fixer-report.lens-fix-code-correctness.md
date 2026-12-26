```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 fix.

**MEDIUM: the new doc sentence in `waitForFixtureProcessesToExit` promises a failure the code does not always give.**

Changed text: "The cleanup fails the test when a killed process is still there after its fixtureProcessPatience." (`internal/loomcli/smoke_helpers_test.go`)

The code checks for overdue processes only once the shared `deadline` has passed, and it drops the `overdue` list when the same pass kills another process. Traced from the code, not run:

- **Another kill in the same pass:** process A is killed at t=0, and a plain process B appears during that wait. At t=10s, A is in `overdue` and B is killed, so `killedAnother` makes the loop `continue` and the deadline moves to 20s. If A exits at 15s, the test never fails, although A outlived its 10s.
- **Early pusher kill with a long patience:** with a patience of 30s, a pusher killed at t=0 and still there until t=20s is never checked, so nothing fails.

The behaviour itself is reasonable, since every killed process still gets at least 10s and the F1 defect is gone. Only the sentence claims too much. A sentence that holds: "The cleanup fails the test when, at the end of a wait, it has nothing left to kill and a killed process has outlived its fixtureProcessPatience."

I found no other fault:

- **Plain process at a 100ms patience:** it is killed at about 100ms and then has 10s.
- **Pusher killed at 90ms:** it is not reported until 10s after its kill.
- **`ProcArgv` failing:** the process is not treated as a pusher and is killed as a plain one at the deadline, as before.
- **Callers and tests:** the signature is unchanged, and the fix added no test.

I made no further tool calls and created no throwaway repository.
