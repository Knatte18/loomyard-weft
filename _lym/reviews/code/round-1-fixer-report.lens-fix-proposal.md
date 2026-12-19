```yaml
lens: fix-proposal
outcome: reported
```

Task: challenging the review's proposals that the fix carried out as proposed (F2–F8).

**MEDIUM — F4: the summary bullet claims coverage the catcher does not have**
- **Changed text:** `_lym/landing/summary.md`, "A panic of a goroutine the loop starts gets the same mark and now ends the driver."
- **The claim is false for the loop's own goroutines.** They are plain `go` statements, namely the child wait (`internal/shedverbs/loop.go` `runChild`, `go func() { waitDone <- child.Wait() }()`) and the signal watcher (`recordTerminatingSignals`). A panic in either ends the driver with no mark, and the next dead-loop stop then blames a kill.
- **The catcher reaches very little.** No `gopanic.Go` call in `internal/shedverbs` runs under `loopCtx`. The three calls (`loopwait.go` 224, 254, 610) are the spawn reaper, the beat goroutine (on `ctx`) and the waiter's watcher. `loopCtx` only flows on to the child runner, the child watch and `Hooks.AfterInterrupt`.
- **The proposal itself said** "Plain goroutines … stay uncaught", and the summary dropped that limit.
- **The code comment is accurate**, since `runLoopInProcess`'s doc says "through its context".
- **Suggested wording:** limit the bullet to goroutines started through the loop's context, and say that a panic on a plain goroutine ends the driver unmarked.

No other findings. For F6, F3 (the roughly 200 KiB figure includes the patterns, because allocations go to the innermost lym frame), F2, F5, F7 and F8, I found no breaking case.

Tool calls (2; no throwaway repositories created):
- Read `inuseBytesByPackage` in `cmd/lym/startheap_integration_test.go`: my context did not show how allocations are attributed to packages, which F3's reason rests on.
- Read the root pre-run in `cmd/lym/main.go` and grepped `gopanic.Go`: my context showed neither the order around the report call nor which goroutines use the context.
