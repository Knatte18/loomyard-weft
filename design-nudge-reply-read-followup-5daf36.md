# Lym-side nudge-and-await for the stops the dobby does not nudge first

`nudge-reply-read-followup-5daf36` · Note · enhancement, dobby, creel

The change has the dobby nudge an agent and read its reply only before idle and row-overrun chases.
Every other stop still sends a piecer that nudges through its nudge verb and reads the creel journal for the reply:
the quiet run notice and the driver, arbiter, gate, verify and unsettled stalls.
Two ways to close the gap: bring the quiet run notice under nudgeFirst before offerPiecer in runNotice (internal/dobbyengine/runnotice.go),
or give the piecer's nudge verb (internal/dobbyengine/piecer.go, ActionPiecerNudge) a bounded wait that reads the reply and prints it.
The ruling on F3 in nudge-reply-read-by-lym left this work outside that run.

The arbiter of run nudge-reply-read-by-lym left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the narrowing, option (a). The dobby's nudge-and-await before idle and row-overrun chases meets the entry's goal for the reported case, and the entry leaves the step's place open. The piecer's own nudge verb and the quiet run notice stay as they are in this run.
