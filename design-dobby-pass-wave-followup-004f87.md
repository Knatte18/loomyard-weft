# Measure dobby pass process starts and CPU per hour after deploy

`dobby-pass-wave-followup-004f87` · Task · research, dobby, batten · starting · Worktree-Create

Once the change that gives no probe-tick pass to a run whose child is driving is deployed, measure the lym process starts and CPU seconds per hour on a hub whose dobby drives about ten runs. Compare the figures with the pre-change waves seen on Neve on 2026-12-18, which were about 30 processes and about a minute of CPU every 30 seconds. The change's run could not give the figure because it needs a deployed build under real load, so the ruling on F2 accepted the gap.

The arbiter of run dobby-pass-wave-cpu left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap. The before-and-after per-hour figure for process starts and CPU cannot come from a branch, so it is measured after deploy, and the run neither waits for it nor delivers it.

The change of run dobby-runs-in-process also needs its after figure here: once it is deployed, the dobby runs every batten pass inside its own process, one goroutine per pass, instead of one lym batten run process per pass. Measure with ps the resident memory and process count of the prime dobby and its lym batten run children while it drives nine runs. Compare with the before figure that run recorded on 2026-12-18 on the installed build: the loomyard dobby at about 361 MiB with four lym batten run children at about 287 to 313 MiB each, five processes and about 1536 MiB in all; the entry derived about 300 MB per pass process for nine runs.

Commit 5b909d441 (lym-idle-process-memory) later bounded the git object cache and lowered the heap growth target of waiting processes, the dobby's included. A memory figure taken on a build holding it reflects that change too, so the difference from the before figure is not due to the in-process passes alone.
