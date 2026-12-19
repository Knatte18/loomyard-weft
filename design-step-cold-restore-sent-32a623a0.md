# Operator step for cold-restore-sent-bytes, asked in question #10157

`step-cold-restore-sent-32a623a0` · Note · user · done

Agent `ly:cold-restore-sent-bytes:darn` of run `cold-restore-sent-bytes` asked, in its question #10157, for a step only the operator can take.

The step: `lym tenter approve`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-cold-restore-sent-32a623a0","status":"done"}'`.
