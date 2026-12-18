# Measure dobby pass process starts and CPU per hour after deploy

`dobby-pass-wave-followup-004f87` · Note · enhancement, dobby, batten

Once the change that gives no probe-tick pass to a run whose child is driving is deployed, measure the lym process starts and CPU seconds per hour on a hub whose dobby drives about ten runs. Compare the figures with the pre-change waves seen on Neve on 2026-12-18, which were about 30 processes and about a minute of CPU every 30 seconds. The change's run could not give the figure because it needs a deployed build under real load, so the ruling on F2 accepted the gap.

The arbiter of run dobby-pass-wave-cpu left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap. The before-and-after per-hour figure for process starts and CPU cannot come from a branch, so it is measured after deploy, and the run neither waits for it nor delivers it.
