No findings.

- The three tick call sites (`Runs`, `RunsOf`, `Severe.Level`) all use the in-tick read. Every remaining caller of `AutonomyWithRefusal` (`wiring.go`, `circling.go`) is outside the dobby tick.
- `stamp` keeps the per-call read, as the review's fix allowed.
- `hubgeom/doc.go:64` is the only doc I found that mentions `AutonomyWithRefusal`. It still holds, because the function is unchanged and the new variant is exported but undocumented there. That is optional polish, not a mismatch.
- The `tickBoard` doc comment ("one board reading per tick", "safe for concurrent use") matches its mutex and its new `readTasks` method.
- `Autonomy` is untouched, so its documented behaviour holds.
- One deviation from the review: `AutonomyWithRefusalFromBoard` takes a `readTasks` func, not a `tasks []boardengine.Task` slice. This keeps the "failed read warns once per episode" behaviour for a failing tick read and reads the board only for a non-prime slug. The doc comment states both.

Throwaway repositories created: none.

Tool calls:
1. `grep -rn` for "once per tick", "one board reading", "TickStarts" and "AutonomyWithRefusal" across `internal` and `docs`. My context did not hold the docs and the other callers.
