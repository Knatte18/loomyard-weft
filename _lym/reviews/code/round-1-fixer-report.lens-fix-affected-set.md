```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I checked whether the F1 and F2 fixes cover every caller and test of the changed symbols.

Findings: no findings.

- **F1, callers of `StandInAnchor`:** I found three outside its definition: `internal/kwinplace/flow.go:346`, `internal/kwinplace/planner_test.go:139` and `internal/kwinplace/recordings_test.go:149`. All pass the new `countsHome` argument, so the review's "Unverified" claim holds: no other caller exists.
- **F1, `kwinplace.Request` constructors:** `internal/reedcli/placewindowchild.go:198` is the only production constructor, and it now sets `PrimeWorktree`. The flow harness `Request` at `flow_test.go:156` sets `ModeOf`, so the harness needed no change.
- **F1, tests relying on a hub home as the stand-in:** the recordings tests (`TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` and the plan recording test) set an all-true or `next` predicate, and the gate passed.
- **F2:** `anchorLabel` is the only changed log site, and the plan log at `flow.go` is its only reader.

Unchecked: the design-doc and `PATTERN` references to the stand-in rule. I made no search for them beyond `doc.go`, which the fixer updated.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `StandInAnchor(`, `firstHubHome(` and `kwinplace.Request{` across the repository. The output was too large and was truncated, because it matched unrelated `Request` types.
2. A narrower `grep` for `StandInAnchor(` and `kwinplace.Request` in `internal` and `cmd`. I used it to list every caller and constructor, which my context lacked outside the files already read.
