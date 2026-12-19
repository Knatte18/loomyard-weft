# Operator step for test-cut-gate-report, asked in question #10332

`step-test-cut-gate-repo-f9c01ed5` · Note · user · done

Agent `ly:test-cut-gate-report:weaver` of run `test-cut-gate-report` asked, in its question #10332, for a step only the operator can take.

The step: `lym peer start   # on septim, then run the peer setup script it prints (inside the distribution), with a lym that takes hub build eb04cb4e8217`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-test-cut-gate-repo-f9c01ed5","status":"done"}'`.
