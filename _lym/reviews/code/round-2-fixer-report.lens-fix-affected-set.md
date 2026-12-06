```yaml
lens: fix-affected-set
outcome: reported
```

Task: check whether the F1 fix covers every site that can mark or classify a setup-screen start as a transient.

**No findings.**

I searched every non-test `TransientAgentStart` and `ErrNotStarted` site outside `shuttleengine`. Each one is covered or can't carry a setup-screen cause:
- **Covered by the fix:** `gatefixer/spawn.go:171` now skips the mark for `ErrSetupScreen`. `shedtransient.Class` tests `ErrSetupScreen` first. `multillm.go` `writerExit` rebuilds the cause from the seat's `SetupScreen` field.
- **Covered before this round:** `landingshed/fixerrun.go:338-354` and the `burlerengine` `review.go:280` and `fix.go:333` cases already exclude a setup-screen start. The chair paths in `multillm.go:218` and `bouncer.go:1058` already use `NotStartedCause()`.
- **`burlerreview.go:488,494` and `burlerfix.go:344`:** they wrap plain `ErrNotStarted` when `result.NotStarted` is set. A setup-screen start never reaches them, because `burlerengine`'s `concludeReview` and its fix-side counterpart return the error instead of a `NotStarted` result when it matches `ErrSetupScreen`. I read only `review.go:280-285`, not `fix.go:333` directly. Its identical guard is shown in the grep output.
- **Webster:** `fixerForkError` unwraps to the cause, so the `ErrSetupScreen` test now placed before the fixer-fork check catches a webster fixer spawn failure.

Two further sites are unchecked:
- **`ErrAgentDied` path:** `writerExit` rebuilds only the not-started case. A setup-screen death through `ErrAgentDied` isn't a start failure and is out of scope.
- **Other `seatRun` constructions:** the assistant `notStarted` path in `seatengine` doesn't set `setupScreen`. Assistants never end the step as writers, so I judged this out of scope.

No throwaway repositories were created.

Tool calls (3 of 6):
1. `grep` for `TransientAgentStart|ErrNotStarted` across non-test, non-`shuttleengine` code. My context lacked the full affected-site set.
2. Read `burlerreview.go:478-498` and `burlerfix.go:334-348`. The grep showed these two sites wrap plain `ErrNotStarted`, and my context didn't hold them.
3. Read `burlerengine/review.go:272-296`. I needed it to see whether a setup-screen error can yield a `NotStarted` result there.
