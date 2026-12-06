---
round: 3
focus:
  - "internal/shedtransient/shedtransient.go#Class: does a start error that wraps shuttleengine.ErrSetupScreen class as no transient on every path, including an error marked with shedengine.MarkTransient(TransientAgentStart) by internal/gatefixer/spawn.go SpawnOrAttach and one wrapped in websterengine's ErrFixerFork, so the shed driver never relaunches the step onto the same first-run screen?"
  - "internal/shedadapters/multillm.go#writerExit and internal/seatengine/engine.go (failed seat start, SeatResult): does a writer seat whose start failed on the setup screen keep that cause, rather than being rebuilt from the start-error text as plain shuttleengine.ErrNotStarted, so Class answers no transient for it?"
  - "Tests for the setup-screen classing in internal/shedtransient: do the cases pin the gate-fixer-marked and fixer-fork-wrapped paths with one broad table, without a per-path test duplicating another?"
---

Focus covers only where the round-2 fix for a setup-screen start must hold.
