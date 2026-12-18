# Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive

`dobby-pass-wave-followup-0ae4d0` · Task · enhancement, dobby, batten · draft

Depends on: [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md), [`beam-stop-strand-followup-637556`](design-beam-stop-strand-followup-637556.md), [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md)

Both parts need one thing: a record of an llm driver's strand state that battenshed reads from a file, without a process, telling a live driver strand from a dead one, such as a heartbeat the driver writes.
The strand reading today is the DriverStrand seam wired in battencli, through the multiplexer.

## Skip idle probe passes

The dobby skips probe passes for an llm-driven running child only while a step holds the child's run lock.
Between steps, a live llm driver still gets a three-process pass on every probe interval,
because the only way to read strand liveness today goes through the multiplexer.
With the record, the dobby skips those passes too.

The arbiter of run dobby-pass-wave-followup-5af1cb left this outside the run when it ruled finding F2 of round 1 at Code-Bouncer.

## Late strand after a `none` revived marker

HaltQuiet treats a `none` revived marker as a spent revive.
When a driver strand appears later in the same halt and then dies,
its once-per-episode revive waits for a status write or a due binary re-step, which never comes for a hand-back halt.
The fix: HaltQuiet treats `none` as spent only while the child's recorded driver-strand state still shows no strand, read from the record above.

The arbiter of run dobby-pass-wave-followup-5af1cb left this outside the run when it ruled finding F4 of round 1 at Code-Bouncer.
