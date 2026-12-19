```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- `holdsPassesForReexec` with `Deps.BinaryReplaced` nil: the start time is reset and it returns false. Correct.
- `holdsPassesForReexec` with `reexecFailed` true: `BinaryReplaced` is never called, the start time is reset and nothing is held. Correct; this is the old behaviour.
- `holdsPassesForReexec` on the first tick that reads the binary replaced: the start is set to now, the start line is logged, the elapsed time is 0, which is under the bound, so the passes are held. Correct.
- `holdsPassesForReexec` with the hold standing 4m10s and then 5m20s (the test's figures, with the harness's 10-second tick): held, then lifted. The lift line logs once, because `d.passesHeld` still holds the previous tick's true value. Ticks after that see false and log nothing more. Correct on the branch; the logged figure is wrong (F2).
- `holdsPassesForReexec` when a second deploy lands at minute 4 of a hold: `changedTwice` sees a new identity whose earlier reading differs, so `Replaced` returns false for one tick. The start time is reset and that tick starts passes. On the next tick `Replaced` is true, a new start is set and the passes are held another 5 minutes. The passes are held about 9 minutes with a one-tick gap, so the bound is not "at most" (F1).
- `holdsPassesForReexec` when one stat fails during a hold (a deploy rewriting the file in place): the same reset follows, and the hold restarts in full on the next tick (F1).
- `holdsPassesForReexec` when the binary reads unchanged again: the start time is reset and nothing is held, with no log line. Correct, though the log then shows a start line with no end (part of F2).
- The `tick` call site (`d.passesHeld = d.holdsPassesForReexec(now)`): it gives the old result while under the bound. Correct.
- What happens after the lift, through `spawn`, `heldExits`, `startReady` and `resumeParkedRuns`: they read `d.passesHeld` false on the lift tick. A run held by a pass exit keeps it in `heldExits`, and `triggerFor` reads it as advanced. With no wake, the loop sleeps at least one probe interval, so the next tick is a probe tick and lists every run (`listRuns`, passes.go:356). A non-probe tick reuses the kept listing, which still includes the run. Correct.
- The re-exec after the lift (loop.go:822-833): `CheckBinary` runs only after a tick when `len(d.flights)==0`. Once the hold lifts, each tick spawns the passes it owes before that check, and a run's exit and its next spawn fall in the same tick. On a hub with several active runs the flights may never drain together, and no hold comes back, so the dobby can stay on the old binary indefinitely. This is the literal behaviour the Idea asks for ("re-exec at the next moment with no pass in flight"), so it is judged in F3 for the handler.
- The new subtest in passes_test.go: its timing works out to 4m10s and 5m20s as its messages say. It checks held before the bound and lifted after it. Correct.

**Findings**

- **F1. MEDIUM, design. `internal/dobbyengine/reexechold.go:22-23`.** A further deploy, or one failed stat, during a hold resets `reexecHeldSince`. That opens a one-tick gap and then a fresh 5-minute hold, so the passes can be held well past `reexechold.go:10` and `doc.go:50`'s "for a fixed bound at most". The log also shows two start lines and no lift line.
  - Evidence: `internal/selfexec/selfexec.go`, `changedTwice`: a stat error sets `hasPrevious=false` and returns false, and a new identity returns `seenTwice=false` on its first sighting. `reexechold.go:22-27`.
- **F2. LOW, design. `internal/dobbyengine/reexechold.go:28` and `:34`.**
  - The lift line logs the constant `reexecHoldBound` ("stood 5m0s"), not `now.Sub(d.reexecHeldSince)`. The real standing time runs up to one tick longer, so the line misreports what its doc comment, `reexechold.go:20`, says the log shows.
  - The start line says the hold lasts "until the re-exec", which the bound makes false.
  - A hold that ends because the binary reads unchanged logs no end line, so its standing time cannot be read from the log.
  - Evidence: `reexechold.go:20,28,30-34`.
- **F3. LOW, design. `internal/dobbyengine/loop.go:822-833` with `reexechold.go:30`.** Past the bound the hold never comes back while the binary reads replaced. The re-exec needs a moment between ticks when nothing is in flight, and a busy hub may never reach one, so the old binary can run without limit. Before this change the hold guaranteed that moment. The record licenses the behaviour, but nothing bounds how long the old binary keeps running.
  - Evidence: loop.go:822 (`len(d.flights) == 0` check after the tick), passes.go:300-302 (spawn in the same tick as the exit), `reexechold.go:30`.
- **F4. NIT, design. `internal/selfexec/selfexec.go`, `Replaced`.** `Replaced` logs at Info on every call that returns true. Past the bound the binary can read replaced for a long time, so every tick now writes that line. The code is unchanged; the lifted hold makes it last longer.
  - Evidence: selfexec.go `Replaced`, the `logger.Info("selfexec: the binary changed on disk", ...)` line.

I created no throwaway repository.

Tool calls:
1. grep of `logOwn` in loop.go and `listRuns` in passes.go: I needed how the log line is written and which runs a non-probe lift tick lists, and the manifest held neither definition.
