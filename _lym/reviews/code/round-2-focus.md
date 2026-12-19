---
round: 2
focus:
  - "In internal/dobbyengine/passpanic.go (panicHalt, PassPanic.Baseline), which writes to batten's status file can lift a panic halt? Check writes by the run's own detached shed loop, which outlives the panicked pass and the re-exec (internal/shedverbs/loopwait.go runUntilStop; StatusModified in internal/battencli/dobbyreads.go), and whether tests cover a write made while that loop is still alive."
  - "In internal/dobbyengine/passpanic.go (reexecForPanic) and internal/dobbyengine/loop.go (reexecWhenIdle, tick, the reexecOwed and reexecFailed state), what happens when selfexec's Reexec fails? Check whether the re-exec is retried, what holds passes and locks meanwhile, whether the replaced-binary hold still works after a later deploy, and how often the failure notice posts."
  - "In internal/dobbyengine/passes.go (passExited, collectExits) and passpanic.go (settlePanicHalts), does a run whose pass panicked stay halted when the state write fails, also across the re-exec?"
  - "For goroutines the in-process pass starts, in internal/battencli, internal/shedverbs and shared packages (internal/fabricengine/originreconcile.go origin probes, reached from internal/battencli/codetipsettle.go; proc, gitexec, fswatch, the creel client), is each one covered by a recover or explicitly accounted for, and does anything refuse a new bare go statement?"
  - "In internal/battencli/inprocess.go (RunPassInProcess), is a goroutine panic that races the pass's own exit, or follows its return, handled as the doc comment says, and is the panicked-pass behaviour driven by a test?"
  - "Do the doc comments in internal/dobbyengine (spawn in passes.go, startReady in starts.go, the package doc in doc.go, the passpanic.go file header) describe every pass hold and the panic halt as the code behaves?"
---

The first two entries cover the open design concerns that keep the loop running.
The others point at the remaining areas of the diff where changes are expected.
