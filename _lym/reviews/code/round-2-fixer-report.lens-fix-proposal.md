```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal as the fixer carried it out. This is the fix-proposal lens.

No findings.

Cases I built and tried to break:

- **`Class` moved to the top.** `Class` now returns the empty class for a setup-screen error even when a mark is already on it.
  - `Mark` then returns the error unchanged, so a pre-existing `TransientAgentStart` mark would still reach the driver through `TransientOf`.
  - The fixer found this at the gate and cut it off at the source: `gatefixer.markTransient` no longer marks a setup-screen start.
  - I grepped every non-test `MarkTransient(` caller. The only `TransientAgentStart` marks are `gatefixer/spawn.go:171`, now guarded, and `landingshed/fixerrun.go:354`, which already carries its own `ErrSetupScreen` guard at line 351. Git-transport marks are unrelated.
  - So no unguarded path remains.
- **Webster fixer-fork case.** `fixerForkError` carries no mark of its own, and the setup-screen check now runs before the `ErrFixerFork` check. The added row (`errors.Join(ErrNotStarted, ErrSetupScreen, ErrFixerFork)`) therefore classes as the empty class. This holds as long as the gatefixer error reaches webster without a mark, which the guard now ensures.
- **Writer seat.** `SetupScreen` is set only where `startSeat` fails for a non-assistant seat.
  - `startSeat` wraps the start error with `%w`, so `errors.Is` still reaches `ErrSetupScreen`; `ModelKey.Wrap` returns the error unchanged unless it is a requirements error.
  - The assistant path (`notStarted`) records no `setupScreen`, but an assistant never ends the step, so `writerExit` never reads it.
  - `NotStartedCause()` with `SetupScreen` false still returns `ErrNotStarted`, so the existing row stays correct.

Three further checks left as notes only, none a finding:

- `shuttleengine.Run.notStartedError` returns a `setupScreenError`, so a real `Starter.Start` plausibly reaches `gatefixer` with the sentinel intact. The gatefixer test uses a stand-in error and cannot confirm this end to end.
- The `shedtransient` rows no longer cover a pre-marked setup-screen error; the gatefixer row now covers that case.
- The `Class` doc comment's new line, "An error that reaches Class already marked is the marker's to keep clear of a setup-screen start", is slightly awkward. It is accurate.

Further tool calls (2):
1. `grep` for `MarkTransient(` and `TransientAgentStart` across non-test Go files. My context lacked a full list of mark sites.
2. Read `shuttleengine/startupsetup.go` lines 44–70 and grepped for the setup-screen error constructors. My context lacked how `Start` produces the setup-screen error.

I created no throwaway repositories.
