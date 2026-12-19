---
round: 2
focus:
  - "A loop run in the waiter's process (runLoopInProcess in internal/shedverbs/loopwait.go, reached from internal/loomcli/drivewiring.go): for each thing runLoop in internal/shedverbs/loop.go does to its own process (named job through proc.HoldNamedJob, signal recording, hooks, pid record, exit marks), is it still correct when that process is the Go driver, on Linux and on Windows, and do teardown and cancel still end the in-flight step child?"
  - "Crash handling of that in-process loop: what happens on a panic in the loop's own goroutine and in a goroutine started through gopanic.Go, what mark reaches the loop log, what the next driver's dead-loop stop reports, and does a test in internal/shedverbs/loopwait_test.go drive these paths?"
  - "The drive tests in tier1 and tier2 that run `lym loom drive` now take the in-process loop path: read them and judge whether each still checks what its name says."
---

The third entry covers ground the last review reports it did not read.
