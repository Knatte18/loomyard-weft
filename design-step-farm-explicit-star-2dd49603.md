# Operator step for farm-explicit-start, asked in question #11624

`step-farm-explicit-star-2dd49603` · Note · user · done

Agent `ly:farm-explicit-start:darn` of run `farm-explicit-start` asked, in its question #11624, for a step only the operator can take.

The step: `On Septim, double-click the desktop shortcut "Farm on-off" (it runs C:\Users\henri\lym-farm\farm.ps1 as administrator). Run it only while the farm is off: a run while the farm is on asks and then runs wsl --shutdown.`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-farm-explicit-star-2dd49603","status":"done"}'`.
