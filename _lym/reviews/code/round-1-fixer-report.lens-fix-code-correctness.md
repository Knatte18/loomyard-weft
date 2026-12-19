```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

1. **BLOCKING**: the `loopCtx` catcher in `runLoopInProcess` (`internal/shedverbs/loopwait.go`, the F4 fix) catches nothing from the loop's own goroutines, so F4's defect still ships.
   - No goroutine that `runLoop` starts goes through `gopanic.Go`. They are all plain `go func`: `loop.go:574` (signals), `loop.go:721` (waitDone), `loopwatchdog.go:199` (`watchIdle`) and `loopwatchdog.go:241`.
   - The `gopanic.Go` calls in `shedverbs` are `loopwait.go:224` (keeper reaper), `:254` (beat, on the unwrapped `ctx`) and `:610` (the waiter's file watch). None runs under `loopCtx`. The only other callers in `internal` are in `battencli/inprocess.go`.
   - Concrete case: `loop.OnWake` panics inside the `watchIdle` goroutine at `loopwatchdog.go:199`, along with `TraceFiles`, `Activity` and `Pause`. The driver dies with no mark in the loop log, and the next dead-loop stop blames "a kill of the loop and its keeper". That is the case F4 described.
   - The review's premise, that the loop's goroutines go through `gopanic.Go`, is false. Applying its fix as proposed therefore does nothing for them.
   - Possible remedy: start those goroutines, at least `loopwatchdog.go:199`, with `gopanic.Go(ctx, ...)`. With no catcher on the context they panic again, so the detached loop behaves as before.

2. **MEDIUM**: two texts claim behaviour the code does not have, for the reason in item 1.
   - `_lym/landing/summary.md`: "A panic of a goroutine the loop starts gets the same mark and now ends the driver."
   - The `runLoopInProcess` doc: "A panic of a goroutine the loop starts through its context is marked the same way".

3. **LOW**: the reworded `loopLockOwner` comment in `internal/loomcli/landingparentlock.go` leaves "otherwise" dangling.
   - It now reads "The lock so follows the loop across its step children; otherwise it is the calling step process".
   - "otherwise" used to answer "when its pid record names a live loop", which is now two sentences earlier.

I found nothing else. I checked these by reading, not by running them: the `runtime.GOOS` gate in `drivewiring.go`, the `os.Unsetenv` placement in `startheap.go`, and the new panic row in the test.

Tool calls:
- grep for `gopanic.` and `go` statements in `shedverbs`, `looplock.go` and `cli.go`: my context did not show which goroutines the loop starts in `loopwatchdog.go` and `loopkeeper.go`.
- `sed` of `loopwatchdog.go:190-260` plus a grep for `gopanic.Go` and `AfterInterrupt` outside `shedverbs`: my context held neither the watchdog's goroutines nor the hook wiring.
