```yaml
lens: fix-affected-set
outcome: reported
```

Findings: one LOW, none above it.

**LOW — `internal/dobbyengine/starts.go:122`**
- The comment above the start step still says "Deps.HubSlots reads that cap and the other dobbies' runs once per tick, only when a start is about to go ahead."
- It is the same stale claim as F1 and F2. `resumeParkedRuns` now reads `Deps.HubSlots` too (`parked.go:152-160`), so a tick can read it twice.
- It also contradicts the new `doc.go:99`, "at most once in its resume of parked runs and once in its start step".
- The review did not name it, but it states the premise F1 and F2 fix, and F1's fix did not reach it.

The other sites I checked are consistent after the fix:
- `loop.go:167`, `loop.go:385` and `loop.go:387` carry the new wording.
- `parked.go:108` already says the resume reads the seam.
- `view.go:128` concerns `beam.max_runs`, not the hub read, so I left it out of the set.

Throwaway repositories created: none.

Tool calls:
1. `grep` over `internal/dobbyengine` and `internal/battencli` non-test files for "once per tick", "start step", "about to go ahead" and "hold starts". My context did not hold these sites outside the edited hunks, and `starts.go:122` was not in any read span.
