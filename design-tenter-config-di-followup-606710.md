# Detect a _tenter/ change at the Bolt pull

`tenter-config-di-followup-606710` · Note · enhancement, shuttle, config

The board entry asks that a Bolt pull bringing in a change to _tenter/ be detected and that lym stop cleanly with the approval as the way forward. This run catches the change only at the next launch's or restart's tenter check start (Runner.checkTenterStart in internal/shuttleengine/tenter.go), and the run reached its review hard cap without building pull-time detection. The work is a changed-paths result from fabricengine's Bolt pull paths (Pull and PullThenCommitWritten), read above fabric by each pull caller, which tells the orch the tenter approve line when the _tenter/ directory changed.

The arbiter of run tenter-config-dir-in-bolt left this work outside the run when it ruled finding F1 of round 2 at Code-Bouncer: The gap is accepted for this run; a Bolt pull that changes _tenter/ is caught at the next launch's or restart's tenter check, which refuses and stops with tenter approve as the way forward, and running sessions keep the policy approved at their start; detection at the pull itself is left to follow-up work.
