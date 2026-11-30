```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone, and its `Added after Discussion` list is empty.
- **P1:** find what the batch estimate leaves out and calibrate it against the measured peaks in `docs/research/weaver-tuning-bench.md`.
- **P2a:** the batch report carries the batch gate's result and names each failure judged unrelated.
- **P2b:** the batch digest shows that result.
- **P2c:** the run summary shows that result.

**Changes and what they trace to:**
1. The `dag` coefficients refit in `internal/batcher/template.yaml` traces to P1.
2. The new calibration doc `docs/research/weaver/dag-estimate-calibration-2026-11-30.md` says what the estimate left out and how the refit was done. It traces to P1.
3. The `internal/batcher/doc.go` paragraph on the profile's fitted coefficients is forced by change 1, because the old "start coefficients are not measured" line went stale.
4. The `docs/research/README.md` index line is forced by change 2.
5. `internal/runplan/report.go` adds `ReportBatchGate`, the result constants and `validateBatchGate`. This traces to P2a.
6. `Distill` in `internal/runplan/digest.go` copies the batch gate into the digest. This traces to P2b.
7. The aliases in `internal/websterengine/runplan.go` are forced by change 5.
8. `digestSummaryLine` in `beginbatch.go` adds the previous-batch line, and `progressDigestLines` and `batchGateText` in `render.go` add the progress-trail line. Both trace to P2b, since they are where the digest is shown.
9. In `render.go`, the `oneLine` closure is dropped for the package-level helper. This is forced by change 8, because `unrelatedFailuresText` reuses the helper.
10. `AppendBatchGateFailures` in `summary.go`, and `appendRecordedSections` replacing `appendRecordedAuditWarnings` in `runlevel.go`, trace to P2c. The removed length guard is forced by moving to two sections.
11. In `webster-body-implementer.md`, the report schema, the rule for `batch_gate` and the `status` rule trace to P2a. The previous-digest line wording traces to P2b.
12. In `webster-template-master.md`, the digest field list and the progress-trail wording trace to P2b, and the summary narrative clause traces to P2c.
13. The `internal/websterengine/doc.go` paragraph is forced by changes 5 to 10.
14. The tests in `beginbatch_test.go`, `report_test.go`, `summary_test.go` and `template_test.go` are forced by changes 5, 6, 8, 10 and 12.

**Decisions and the changes that build them:**
- P1 is built by changes 1 and 2, with 3 and 4 forced.
- P2a is built by changes 5 and 11.
- P2b is built by changes 6, 8, 11 and 12.
- P2c is built by changes 10 and 12.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has at least one change building it. P1's idea names "the master's carried context", which the calibration doc covers under Limits: a Webster fork inherits Master's context and none was measured. The refit itself covers only the measured `dag` profile, which is the profile the entry's "Seen" paragraph describes (its 200k budget). I count that as the entry's own scope, not a gap.

Tool calls: none.
