# Driver liveness record for the whole life of an llm driver session

`dobby-pass-wave-followup-a0c69b` · Task · enhancement, dobby, batten

Depends on: [`dobby-pass-pause-followup-ed4690`](design-dobby-pass-pause-followup-ed4690.md), [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md), [`test-cut-shed`](design-test-cut-shed.md)

The driver beat is written only by the --until-stop waiter (internal/shedverbs/loopwait.go writeBeat). Two cases are left out. First, while an llm driver handles a yielded step or a loop error stop, the child's shed state stays running and no waiter runs, so after DriverBeatStale childDriving reads the driver as not driving and the dobby gives a probe pass at every tick. Second, a driver strand that comes up in a halt and dies before it runs a waiter writes no beat, so HaltQuiet still reads the none revived marker as spent and never revives it. Closing both needs a record the driver session writes for its whole life, for example from a per-event hook of the driver session if one runs there, read by DriverBeatLive and strandSeenSinceNone in place of the waiter's beat. The arbiter of run dobby-pass-wave-followup-0ae4d0 accepted this gap when it ruled finding F1 of round 1 at Code-Bouncer.

The arbiter of run dobby-pass-wave-followup-0ae4d0 left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Option (a): the --until-stop waiter's beat stands as the board entry's record of a live llm driver. It skips passes for a running child while a waiter runs and for DriverBeatStale after it, and lets HaltQuiet revive a late strand once that strand has run a waiter. Two gaps are accepted: a driver handling a yield or error stop with state running, and a strand that dies before its first waiter.
