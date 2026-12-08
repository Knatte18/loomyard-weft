# Measure the dobby's CPU after the shared go-git object store

`dobby-cpu-cost-followup-4195df` · Note · enhancement, dobby

Task dobby-cpu-cost landed a shared go-git object store per common git directory. With it, a process decodes a repository's pack indexes once per pack set instead of once per fresh handle. Before the change, that decoding was the dominant measured cost of each probe tick.
The board entry asked for an event-driven dobby (wake on change, a timer only for the dobby's own deadlines, no work on an unchanged tick) and a CPU profile. Ruling parent-98a71c deferred both.
Once the change is installed, measure the prime's `lym beam dobby` CPU while runs are in flight, the same way as the 2026-12-08 figure (about 15 % of a core on average, 44 % in a 10 s sample).
Only if it still costs much while waiting, profile it and make the probe tick event-driven in internal/dobbyengine/loop.go, where probeDue is set on time alone.
That design must settle how the probe sees agent activity and process liveness without polling, since no file event announces them.
Two test weaknesses from the round-2 review belong here too:
- The step "a broken pack index fails object reads and is not kept" in internal/gitrepo/gogit_test.go changes the .idx file's size, so it does not pin that a failed build is dropped. A same-length corruption, plus an assertion that the error is not plumbing.ErrObjectNotFound, would pin it.
- The forcePackIndexFreeze comment in internal/gitrepo/parity_test.go overstates why the packed object resolves.

The arbiter of run dobby-cpu-cost left this work outside the run when it ruled finding F11 of round 2 at Code-Bouncer: Accept the gap. The shared go-git object store is this task's answer, as ruling parent-98a71c settles, and the code stays as it is. The event-driven loop and the CPU profile are not built in this task.
