```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes through the fix-code-correctness lens.

**Findings**

1. **BLOCKING**: `handTidy` in `internal/autonomyengine/tidy.go` panics on a nil map once it mails a report whose removal list is `none`.
   - The changed text is the post-mail `updateCache` callback: `memory := c.Tidy[line.ReportPath]; memory.Mailed = true; c.Tidy[line.ReportPath] = memory`.
   - The old code only deleted from `c.Tidy`, which is safe on a nil map. The new code assigns to it, with no `if c.Tidy == nil { c.Tidy = map[string]tidyMemory{} }` guard.
   - The per-note loop is the only place that creates the map, and it runs only for a listed removal.
   - A report whose `## Removals` list reads `- none` never enters that loop, so `c.Tidy` is nil. The `omitempty` JSON tag gives the same nil when the cache is read back with no tidy entries.
   - Run step by step: `mailOutcome` returns `OutcomeMailed`, then the callback assigns into the nil map and panics inside `state.UpdateJSON`.
   - `Module.Hand` holds its lock through a `defer`, so the panic reaches the dobby process.
   - No test covers it: the flow test's report always lists removals, so the red-check never touched this path.
   - Fix: add the nil-map guard before the assignment, as the per-note loop does.

2. **LOW**: the early return in `handTidy` for an already-mailed report assumes each report path is handed once.
   - The report path comes from `tidy.ReportPath` in `internal/dobbyengine/tidy.go:357`, and `internal/dobbyengine/doc.go:624` documents it as `.lym/beam/tidy/<UTC timestamp>.md`.
   - A timestamped name is unique per tidy, so I found no defect. The assumption is only as strong as that naming.

The other changes ran clean: F1's `moduleTick` guard, F3's `OperatorText` path, and F6's `mailWaiting` failure path. A repeat failed start does not re-mail the same waiting issue, because the first mail records it in `Intake.Waiting`. Each new or changed assertion the red-check broke failed as intended.

**Tool calls**
1. `grep` of `ReportPath:` and tidy-report names in `internal/dobbyengine`, to check whether report paths are reused. My context had no source for the path's origin.

No throwaway repositories created.
