# Surface a background pairing's lacking-package notice

`farm-pair-per-ma-followup-3ff309` · Task · enhancement, farm · starting · Worktree-Create

Depends on: [`farm-pair-per-machine`](design-farm-pair-per-machine.md)

When a gate call pairs a hub in the background with a farm machine that trusts the key but lacks some of the hub's packages, pair still starts the farm. Its line asking for the setup script to run again goes only to .lym/farm/join.log, so the operator may never see it. A gate call that finds the hub paired could warn, naming the setup script, for as long as the hub's farm machine lacks one of its packages. For example, pair could write the lacking list into a file in the farm directory and clear it once nothing is lacking. The per-machine pairing run accepted this gap and left the warning out of scope.

The arbiter of run farm-pair-per-machine left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap. A background pairing's lacking-package notice stays in the farm directory's join log, which farmdoc.go and docs/gate-farm.md already name as the detached pairing's output; no change in this run.
