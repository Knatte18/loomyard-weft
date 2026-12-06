```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set for consistency with its siblings and twins.

No findings.

- The burler twins (`internal/shedadapters/burlerfix.go:344`, `burlerreview.go:488` and `:494`) rebuild plain `ErrNotStarted` only when `result.NotStarted` is true.
- `burlerengine` sets `NotStarted` only for `ErrNotStarted && !ErrSetupScreen` (`review.go:280-283`; `fix.go:333` is the same guard, read only by grep). A setup-screen start returns an error instead, so those paths never see it.
- `landingshed/fixerrun.go:338-343` was changed in round 1 and keeps `ErrSetupScreen`.
- The new `SeatResult.SetupScreen` is set at the same site that sets `startError`, copied in `result()`, and read in `writerExit`. No other consumer of `SeatResult.StartError` rebuilds an error from it (`burlercli/run.go:281` only logs it).
- The `seatRun.setupScreen` comment is accurate.
- `markTransient` also covers `abandon`, where the cause is a resolve, register or save failure and never a setup-screen error, so the guard is a no-op there.
- The `Class` doc comment orders the cases as the code does, and the `ErrNotStarted` case sits after the setup-screen test.
- The `shuttleengine/doc.go` claim that a setup-screen start is never launched again now holds on the gate-fixer, fixer-fork and writer-seat paths.

Calls: 3, no throwaway repository created.
1. Grep of `StartError` and `ErrNotStarted` outside tests: to find sibling consumers and twin rebuild sites.
2. Read `burlerfix.go:335-348` and `burlerreview.go:480-497`: to see whether those twins rebuild `ErrNotStarted` from text.
3. Read `burlerengine/review.go:274-296`: to see whether a setup-screen start can reach those twins with `NotStarted` set.
