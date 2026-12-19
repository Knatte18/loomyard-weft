---
round: 1
focus:
  - "Goroutine coverage (internal/shedverbs, internal/battencli and what a pass reaches from them): the Goal asks for a recover on every goroutine the batten and shed pass path starts. Trace the remaining bare `go` statements, including those in shedverbs/loop.go, loopkeeper.go and loopwatchdog.go and in packages the pass calls into, and settle for each whether an in-process pass can reach it. Also check whether anything enforces the rule for goroutines added later."
  - "Panic recipients and context (internal/gopanic, battencli/inprocess.go): settle whether every gopanic.Go call on the pass path receives a context that carries the pass's catcher, and what happens when a goroutine panics after RunPassInProcess has returned or after a normal exit code was already chosen."
  - "Waiters on a panicked goroutine (inprocess.go, shedverbs/loopwait.go): after a recovered goroutine panic, check channels that are then never closed or sent, and the pass goroutines still running: shared writer `out`, `inProcessPass` fields, the in-process run record, stopWatch."
  - "Halt on every path (internal/dobbyengine passes.go, parked.go, loop.go, passpanic.go): does a panicked pass of each kind, first pass and resume included, end up marked, and does any spawn route (held exits, lift pass, first-pass retry, board-push retry) pass a halted run or pass any run while the re-exec is owed?"
  - "Halt lifting (passpanic.go panicHalt, state.go): check the baseline rule across images, including zero or missing status times, a mark for a run not listed or dropped from state, a failed or held re-exec (holdReexec in beamcli/dobbydeps.go), a nil Reexec, and whether the way forward in the notice (`lym batten run <slug>`) actually writes the status so the halt lifts."
  - "Re-exec safety (selfexec.Reexec, reexecWhenIdle): settle what else is in flight that the exec would cut short, how Reexec behaves on a binary replaced mid-write or already marked failed, and whether a repeatedly panicking pass or a failed exec can loop."
  - "Tests: check which of the new behaviours (mark and lift, pass hold, re-exec when idle, goroutine panic in RunPassInProcess) a test exercises, and whether changed tests, including the unix integration test in shedverbs, were in a tier that runs."
---

Seed for round 1. The decision record holds only the Goal and Idea; its other sections are empty, so the Goal is the answer key for scope.
