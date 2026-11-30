```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings (lens `fix-consistency`).

1. **LOW**: the unchanged `passTrigger.Advanced` doc, `internal/dobbyengine/passes.go:158`, is stale after F3.
   - It says "Advanced is the exit, read this tick, of a pass that moved the run on or refused to continue it."
   - F3 keeps `d.exitsRead` across a tick that fails before planning and clears it only after the planning loop. `triggerFor` can therefore set `Advanced` from an exit read on an earlier tick.
   - The fix updated the twin docs on `exitsRead` (`loop.go:448`, "read and not yet planned") and on `collectExits` (`passes.go:452`), but not this one. Dropping "read this tick" in favour of "read and not yet planned" makes it agree.

Everything else I checked agrees:
- **`nextWait` rename:** its caller variable and `TestNextWait` match it.
- **Docs of the wake:** the `doc.go` and `pattern/PATTERN-daemon-wakeups.md` wording still holds.
- **Change description:** the new test lines match the tests added.

Tool calls:
- One Bash call: read the branch diff of `doc.go` and the `PATTERN` file, which my context lacked, and grepped the package's comments for twins of the exit and wake wording.
