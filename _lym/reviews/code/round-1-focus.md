---
round: 1
focus:
  - "internal/dobbyengine/pauselift.go, nextPauseEpisode and stoppedWhileCovered: does the hand-back it records match D4's 'the hand-back for that pause'? Trace a stop unrelated to the pause made while covered, a run stopped before the pause, a stop before the first tick, a second pause before the lift is answered, and overlapping hub and slug entries."
  - "StoppedAt from newestEntryAt (internal/battencli/dobbyreads.go) against PausedSince: do the two timestamps have the same precision and clock, and does the covering entry Coverage returns give the pause time the comparison needs when several entries cover the run?"
  - "The lift pass end to end (planLiftPass, liftResumable, drivePasses in internal/dobbyengine/passes.go, then internal/battencli/arm.go): for each stopped state and verdict it admits, including a batten step refused for a pause, does the spawned pass resume the run with --no-wait on the child, and is the lift kept until that resume succeeds or the run moves on, across a dobby restart and a failing or refused pass?"
  - "'Never resumed' for holds: the held mark is taken from what the dobby sees at its ticks. Settle whether any ordering of setting a hold, resuming its slug, lifting a hub or operator pause and restarting the dobby lets the lift resume a held run, and whether every dobby path that spawns a pass respects a standing hold."
  - "Hold reason on entries in internal/tenderengine (pause.go, resume.go, bolthold.go): check what a no-slug resume still clears or sends for a held slug, what an adopt hold's replacement and re-write of entries do to the reason, and what a pause of an already-live scope with a reason runs besides setting it (Owner, Record, Added, sessions, interrupts)."
  - "keepAsHold and SyncBoltHold against D4's bolt-hold replacement: which readers of Entry.Caller, Coverage.Held or BoltHoldReport see the changed entry or the new Holds field, including the syncBoltHold caller in internal/dobbyengine/catchupwait.go, and do any need to act on it?"
  - "Acceptance criterion D4 against the tests: is each clause pinned, including the no-wait refusal that does not block the tick and succeeds on a later tick, and the hold over an operator slug pause and over a bolt-hold entry, neither resuming the run?"
  - "_lym/landing/summary.md and the changed docs and help text: check each claim against the code, and whether the Merge danger blast radius covers everything the diff can break, given that it changes tender pause and resume and the pause record as well as the dobby."
---

The answer key is the decision record alone.
Its `Delivers` line puts the driver rows of D4 outside this task, so the lift, the hold and the bolt-hold replacement are what the diff is measured on.
