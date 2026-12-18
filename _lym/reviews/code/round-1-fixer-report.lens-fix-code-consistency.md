```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F3 change set agrees with its surroundings.

**Sets left unchecked:** none. I searched once across the repository for the field, the report keys, the new names and the old "ran" wording, which covers F1–F3. The counter implementations are `goJSON`, `vstest` and `junit`, and all three have `Started`. The places that name the report keys (`doc.go`, the `report.go` help, `docs/gate-farm.md`, `_lym/landing/summary.md`) agree.

**Findings**

1. **LOW**: the `startedTests, startedBinaries` field comment in `internal/gatecli/tierrun.go:34-36`. `mergeCopies` leaves both fields zero on a `--copies` result.
   - The comment says they count what "the run's commands started", with zero only "for a counter that does not read packages".
   - `mergeCopies` (`internal/gatecli/copies.go:109-165`) builds `tierResult{record: results[0].record, copies: results}` and sums counts and `Launches`, but not the two new fields.
   - No current reader is affected: `runSkippedHere` gets its result from a single local attempt through `rerunInSlots`.
   - Either sum the two fields in `mergeCopies` or say in the comment that a merged copies result leaves them zero.

2. **LOW**: two comments still say the local run "ran", while the fix changed the same wording to "started" in `doc.go`, `farmdoc.go`, `report.go`, `report_test.go` and `docs/gate-farm.md`.
   - `internal/gateslot/runlog.go:161`, the `RunRecord.SkippedRerun` field comment: "SkippedRerun is what the local run of the tests a passing farm attempt skipped for what the farm lacks ran."
   - `internal/gatecli/farmroute_integration_linux_test.go:171`: "says the local run of the farm-skipped tests ran".

**Tool calls**
- One `git grep` over the whole repository: my context held only searches of `internal`, `docs` and `_lym/landing`, run before the edits.

I created no throwaway repositories.
