```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed functions and branches through the code-correctness lens.

**Functions and branches, the case I ran for each, and the verdict**
- `loomshed.NewFrictionReflect(name)` with `name = ""` (as `shape_test.go` passes it) returns a non-nil `*frictionReflect` and cannot fail. Correct.
- `frictionReflect.Call` with a live context: `entryErr` returns nil (`ctx.go:14`), and the call returns `Done` with an empty `OutputPointer`. Correct.
- `frictionReflect.Call` with a cancelled context: `entryErr` returns "loomshed: Friction-Reflect: context cancelled before run started", so the outcome is `""` and the error is non-nil. The engine sees an error rather than a Done, which matches the summary's design choice. Correct.
- `shedrecipe.frictionReflectEntry` with an unknown config key: `configRejectUnknown` still refuses it before the constructor runs. With an empty Config it returns the stub with a nil error. Dropping the nil-closure refusal is right because no closure remains. Correct.
- `loomPostRun` (arm.go 619–644):
  - `RunDone` with a nil `runErr` falls through the switch, reports `skipped` and writes no note. Correct, per D1.
  - A non-nil `runErr` behind a `failed` status gives `failedHalt` ok, then `reflectHalt` writes the note and returns `skipped`. Correct.
  - A non-nil `runErr` with no matching failed status returns `skipped` and writes nothing. Correct.
  - `RunBlocked` writes the note and reports `skipped`. Correct.
  - `RunAwaiting` and `RunPaused` report `skipped`. Correct.
- `loomAfterStep` (halt.go 151–171):
  - `StateDone` now reaches the final return `skipped`; the old `rowFrictionStatus` arm is gone. Correct.
  - `StateBlocked` writes the note and reports `skipped`. Correct.
  - A step error that is `ErrShedBusy` skips the voucher; any other step error records it, then the halt check runs. Unchanged and correct.
  - The `switch`→`if` rewrite keeps the same semantics.
- `reflectHalt` with an empty `frictionDir` returns `skipped` and writes nothing. Unchanged, and the comment edit is accurate.
- The `wiring.go` hunk removes the `ReflectFriction` and `reflectionShuttle` assignments and nothing reads either any more. `c.registry` and `c.parentName` are still read elsewhere (`arbiter.go:156` and `:210`, `start.go`), so no field is left dead. Correct.
- `frictionengine.buildReflectionSpec` / `RenderReflectionPrompt` / `renderNoteList` are unchanged, and every `Deps` field they read is still present. With `notes = nil`, `renderNoteList` returns `""` with no panic. Correct.
- `loomengine` removes `LoomFrictionArchivePrefix` and `LoomFrictionLock`. The one remaining test caller, the preflight integration test, now builds `LoomFrictionDir(l)+"-20261103-120000"`, the same string the removed accessor produced. Correct.
- `loomrecipe` `TestFrictionReflect_StubEndsTheRun`:
  - From Finalize: the faked Finalize returns Done, the stub then returns Done and the run ends done at `Friction-Reflect`, with `finalize.calls` at 1. Correct.
  - Resuming at `Friction-Reflect`: Finalize is not called (0 calls), and the stub ends the run. Correct.
  - The type assertion `env.Shuttle.(*shedfake.Shuttle)` holds, because the fixture wires `newLoomShuttle` (`fixture_test.go:218–223`). Correct.

**Findings**
None. No changed function or branch gives a wrong result, swallows an error, or leaves state inconsistent on a failure path.

**Tool calls**
1. `loomshed/ctx.go` `entryErr`, `halt.go` 140–172 and the `loomrecipe` fixture's Shuttle wiring. My context had only diff hunks for these, not the full bodies, and the stub's cancelled path and the type assertion depend on them.

I created no throwaway repositories.
