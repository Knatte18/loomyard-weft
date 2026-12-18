```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record and checked every Goal point for a change that builds it.

**Decisions** (a decision record alone; it has no `Added after Discussion` entries and no `## Rulings`):
- G1: give the local rerun's tests run their own field in the run record.
- G2: give the local rerun's test binaries started their own field in the run record.
- G3: give the same figures their own fields in `lym gate report`.

The Goal's second paragraph only explains the arbiter's ruling for the earlier run. It asks for no change.

**Per change:**
- C1, `internal/gateslot/runlog.go:161-164, 233-239`: adds the `SkippedRerun` type and the `RunRecord.SkippedRerun` field (`skipped_rerun`). Traces to G1 and G2.
- C2, `internal/gatecli/farmroute.go:772, 800`: `runSkippedHere` fills `SkippedRerun` from the local run's record, and its doc comment gains one line. Traces to G1 and G2.
- C3, `internal/gatecli/report.go:246, 338-341, 385, callCounts`: sums the field per call and prints `skipped_rerun_tests` and `skipped_rerun_binaries` on each call row. Traces to G3.
- C4, report help text in `report.go` Long: commit cea72f7d2 added a line and commit 64705aef5 removed it. The net diff leaves Long unchanged. Neither traces to a decision nor is it unrequested scope; it is a no-op over the range.
- C5, `internal/gatecli/doc.go:880-882`, `internal/gatecli/farmdoc.go:351-352`, `docs/gate-farm.md:615-616`: the package and user docs name the new record and report fields. Forced by C1 and C3, which would otherwise leave these docs stale.
- C6, `internal/gatecli/report_test.go` (new records' `SkippedRerun`, expected call fields): forced by C3.
- C7, `internal/gatecli/farmroute_integration_linux_test.go` (`wantSkippedRerun` and its assertion; fixtures now open with a `start` event and give the `run` event a time): forced by C2. The counter derives `Launches` only from a package `start` event and a later timed event (`counters.go:581-597`), so the fixtures need both to show a binary.

**Per decision:**
- G1: C1, C2 (with C5 and C7 forced).
- G2: C1, C2 (with C5 and C7 forced).
- G3: C3 (with C5 and C6 forced).

**Findings:** none. Every change traces to a Goal point or is forced by one that does. Every Goal point has a change that builds it. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

One note outside this lens, for the handler: because C4 nets to nothing, the report help text does not name the new fields. The change description says it does (`_lym/landing/summary.md:20`, "the report's help text ... name the new fields"). This is a change-description finding, not a scope finding.

Tool calls: none. I created no throwaway repository.
