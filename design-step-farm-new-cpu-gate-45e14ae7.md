# Operator step for farm-new-cpu-gate-times, asked in question #11566

`step-farm-new-cpu-gate-45e14ae7` · Note · user · done

Agent `ly:farm-new-cpu-gate-times:darn` of run `farm-new-cpu-gate-times` asked, in its question #11566, for a step only the operator can take.

The step: `On Septim: lym peer list and lym farm --probe, fix what they name so that Septim's farm server connects, then tell ly:farm-new-cpu-gate-times:darn when lym gate status shows the farm up.`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-farm-new-cpu-gate-45e14ae7","status":"done"}'`.
