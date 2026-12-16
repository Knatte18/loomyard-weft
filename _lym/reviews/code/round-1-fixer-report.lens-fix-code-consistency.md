```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F2–F4 change to `internal/dobbyengine/loop_test.go`.

Findings whose set I left unchecked: none.

no findings

Tool calls:
1. `grep` for `.Call(context` in the `internal/dobbyengine` tests (F2 set; my context did not show the other dobby tests). The changed test holds the only row call.
2. `grep` for `SpawnConfirmedFile`, `cutPassPID` and `pidMarker(1)` in test files (F3 set; only part of the battenshed tests was in context). No sibling writes a hard-coded foreign pid.
3. `grep` for `DriverAlive` and `cutPassPID` across `internal` and `docs` (F4 set; other stubs and references were not in context). The other stubs serve other tests and seams, and nothing refers to the removed field.

No throwaway repository created.
