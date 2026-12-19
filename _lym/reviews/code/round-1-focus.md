---
round: 1
focus:
  - "internal/shedverbs/loopwait.go (writeBeat, runUntilStop, waitLoopEnvelope) against the record's need for a signal telling a live driver strand from a dead one: in which phases of an llm driver's life does a waiter run at all (mid-loop between steps, after an envelope is delivered, at a hand-back halt, a late strand that has not yet called --until-stop), and what do the two readers conclude in each?"
  - "Who else can write the beat: trace every caller that reaches runUntilStop (operator, Go driver, broker loom-step, arbiter relaunch, a waiter that outlives its driver session) and settle whether a fresh or newer beat can then be read as a live driver strand that does not exist, and what follows for skipped probe passes and the revive."
  - "internal/battenshed/innerrun_haltquiet.go (strandSeenSinceNone, reviveDeadDriver): walk the sequence of marker and beat modification times across several passes (no strand, strand comes up, strand stays live, strand dies, attempt recorded). Does HaltQuiet return to quiet in each state, and is the late strand revived once as the record asks?"
  - "internal/battencli/dobbyreads.go (childDriving, childHaltQuiet) with DriverBeatStale: for a driver that dies, how long does a still-fresh beat hold passes off, and does some trigger bring the next pass and revive once it goes stale? Also check the beat path is the one the child's waiter writes (run id and worktree on both sides)."
  - "Test reach: which new behaviour has a test that would fail without it? Look at the live-beat branch of childDriving, the stale threshold of DriverBeatLive, the re-dating of a none marker in reviveDeadDriver, and the changed waiter test in loopwait_test.go."
  - "Layering and the loosened check: is battenshed importing shedverbs (seam_enforcement_test.go allowlist) consistent with the package's import invariants and the Loosened-Check trailer of 778e1fa7d, or does the beat reader belong in a lower package?"
  - "Claims in the changed comments and docs (battenshed/doc.go, dobbyengine/passes.go and doc.go, shedverbs/doc.go, PATTERN-lym-files.md): does each agree with the code, including that a live llm driver keeps the beat live between steps and that the beat costs no process?"
---

Seed pass: no round has been judged yet. The entries are questions for round 1, not findings.
The path named as the artifact list holds the decision record itself, so it was read as the answer key.
