# Renew a failed login for runs waited on from inside a tent

`tented-token-exp-followup-260d78` · Note · enhancement, shuttle, claude

A tented session's failed login is now renewed only when the process waiting on its run is outside every tent. A run waited on from inside a tent, such as a producer run that a tented loom driver's background loop waits on, gets only the notice naming lym claude login <account>. To renew those runs, a process outside every tent, such as the hub's dobby, has to run the renewal for them. That needs a design of its own, which the run tented-token-expiry-restart did not hold, so its ruling on review finding F2 accepted the gap.

The arbiter of run tented-token-expiry-restart left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap (option a). A run whose waiting process is inside a tent, such as a loom-driven producer run, gets the detection and the one notice and is never renewed. This is the record's not-renewed path. The fixer adds a Design decisions bullet to the change description that says so.
