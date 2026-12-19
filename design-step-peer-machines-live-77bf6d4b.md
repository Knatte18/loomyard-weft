# Operator step for peer-machines-live-trial, asked in question #9844

`step-peer-machines-live-77bf6d4b` · Note · user · done

Agent `ly:peer-machines-live-trial:darn` of run `peer-machines-live-trial` asked, in its question #9844, for a step only the operator can take.

The step: `lym peer approve neve --hubs https://github.com/Knatte18/loomyard.git --slots 1`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-peer-machines-live-77bf6d4b","status":"done"}'`.
