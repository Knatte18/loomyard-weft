```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Sets left unchecked: F1, F2, F12 and F14. I did not rerun their searches. I searched for the F4, F8 and F9 texts, and for callers of the symbols changed by F7 and F10. I did not search for twins of F13 or F15.

**Findings**

1. **LOW** — `internal/beamcli/doc.go:67`, an unchanged twin of the F9 fix.
   - It still says of a new beam: "It starts with no `beam.autonomy` of its own, so it inherits the level above it."
   - F9 added the exception to the same sentence in `docs/overview.md`, and `internal/pawlengine/doc.go:14` states it too.
   - A self-driven beam under an approved goal gets `beam.autonomy: on` at Beam-Up, so this package doc now contradicts both.

2. **LOW** — the `GoalWork` type doc in `internal/dobbyengine/goalautonomy.go`, left stale by the F10 fix.
   - It reads: "GoalWork is where the work under the goal of the dobby's own beam stood at the last tick that read it. The empty value means no approved goal stood."
   - `RecordGoalWorkGoing` now writes `going` outside any tick, from start-goal and from Beam-Up.
   - `SetOff` in `startgoal.go` also reads a non-empty value as "work under this goal was recorded".

**Tool calls**
- grep for start-goal and auto on/off texts in `contracts`, `docs`, `internal`, `pattern`: the context held only the files the findings named.
- grep for "only the operator sets the level" statements: needed to cover the F8 set.
- sed of the `docs/overview.md`, `board-policy-goal-spec.md` and `template.yaml` passages those greps hit: not in context.
- grep for other callers of the changed symbols: not in context.
- grep of the package docs for Beam-Up autonomy text: not in context.
- sed of `internal/beamcli/doc.go:60-70`: only lines from 72 on were in context.

No throwaway repository was created.
