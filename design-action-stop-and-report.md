# Stop a running action, tell the orch and the operator how it went, and settle a script that replaces lym

`action-stop-and-report` · Task · feature, dobby, config, stencil, hibernate, docs · starting · Worktree-Create

Decision record: [Sketch](decision-action-stop-and-report.md)

Depends on: [`action-runner`](design-action-runner.md)

Filed from the Sketch `script-entries`.

Takes: The runner, the run record and the settling decision of action-runner, and the board's reading of what waits on an action from action-entry-kind. The task away-for-auto-and-slack has landed: away is now a state of each orch, and the knock-offs of D8 follow it through the existing path with no rule of their own.
Delivers: D10: whole. D4: the runner's reads of the stop mark before the script and before any outcome. D5: the settling rows on a stop mark, and replaces_lym whole: its config key, the wait for the dobby to run the installed binary, the host that cannot re-exec and the 30 minutes. D8: whole; the entries still held join the failed line with action-landing-holds, which adds them to the board's reading of what waits on an action. The wait reason of hibernate and of a hub pause names the action while its runner holds the land lock.
Exports: The stop of internal/actionengine, called by the verb lym action stop. The relay kind of a failed action in internal/relayengine and its stencil, used by the dobby's report. The event kinds of the start and the settling in internal/hubevents, recorded by the dobby's step. The key replaces_lym, read by the settling.

The part changes these packages:

- internal/dobbyengine (about 330 changed lines)
- internal/actionengine (about 250 changed lines)
- internal/actioncli (about 130 changed lines)
- internal/beamcli (about 90 changed lines)
- internal/relayengine (about 60 changed lines)
- contracts/stencils (about 40 changed lines)
- internal/hibernatecli (about 40 changed lines)
- internal/hibernateengine (about 30 changed lines)
- internal/hubevents (about 20 changed lines)
- internal/actionconfig (about 20 changed lines)
- cmd/lym (about 10 changed lines)
- docs (about 20 changed lines)
