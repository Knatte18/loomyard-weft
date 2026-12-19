# Measure the re-exec hold over a day and retune its bound

`dobby-reexec-hol-followup-ef7bb3` · Task · enhancement, dobby · draft

Depends on: [`dobby-reexec-hold-bound`](design-dobby-reexec-hold-bound.md)

The five-minute bound on how long a replaced lym binary holds every pass (reexecHoldBound in internal/dobbyengine/reexechold.go) rests on estimates from one morning's landing times, since the dobby's log had no line for a hold's start. The bound now logs a line when each hold starts and one naming how long it stood when it ends. Once it has landed, measure the holds over a day of landings from those lines, and retune reexecHoldBound if the figures call for a different value. The ruling on the run's F2 accepted the morning's estimate and leaves this measurement outside the run.

The arbiter of run dobby-reexec-hold-bound left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap: the one-morning estimate stands as the measurement, since it shows holds of about 5 to 10 minutes that stop every run's next pass, which meets the Idea's condition that the hold costs runs real time. Keep reexecHoldBound at five minutes. The fixer adds one sentence to the summary's '## Why five minutes' section saying the figures cover one morning of 2026-12-19, not a day of landings.
