```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if the behaviour broke.

**Per behaviour, the test that pins it**

- **`validateBatchGate` rejects an unknown result:** `TestParseReport_Rejects` row "an unrecognized batch gate result" (`internal/websterengine/report_test.go`).
- **It rejects unrelated failures on a passed gate:** row "unrelated failures on a passed batch gate".
- **It rejects an OK report over a failed gate that lists no failures:** row "an OK report over a failed batch gate naming no unrelated failure".
- **It rejects an empty unrelated entry:** row "an empty unrelated failure".
- **It accepts a FAILED report over a failed gate with no unrelated list:** `TestReport_RoundTrip` row "FAILED with a failed batch gate and no unrelated failure".
- **It accepts OK over a passed gate, and OK over a failed gate that lists failures:** `TestReport_RoundTrip` rows "OK with a passed batch gate" and "OK over a batch gate red on unrelated failures".
- **`Distill` carries `BatchGate` on OK (Done) and FAILED (Stuck):** the `distill(got).BatchGate` assertion in `TestReport_RoundTrip`.
- **`Distill` carries `BatchGate` on NEEDS_PARENT (Waiting):** none. No round-trip row has a NEEDS_PARENT report with `batch_gate`.
- **`digestSummaryLine` adds `batch gate=failed unrelated=…` for a failed gate and nothing for a passed one:** the two new rows in `TestBeginBatch_PromptFile` (`beginbatch_test.go:384-404`).
- **`progressDigestLines` renders the `batch gate:` line as `failed; judged unrelated: …`, `passed` or `not reported`, with line breaks collapsed:** the extended `TestRenderBatchLists` progress row (`template_test.go:1195-1227`).
- **`AppendBatchGateFailures`:**
  - It does nothing for passed, nil and failed-without-unrelated gates: `TestAppendSummarySections` row "no batch gate red on unrelated failures is a no-op".
  - It lists batches in execution order and collapses line breaks: the row "each red gate's unrelated failures follow the existing content in execution order" (`summary_test.go:101-122`).
- **`appendRecordedSections` appends the batch gate section to `summary.md` when the run ends:** none. `runlevel_test.go:2176,2210` pin only the Audit warnings section at run end. No test drives a run whose state records a red gate judged unrelated. If the `AppendBatchGateFailures` call were removed, no test would fail.
- **`AppendAuditWarnings` is now called with an empty list:** `TestAppendSummarySections` row "AppendAuditWarnings(dir, nil)" pins the no-op (`summary_test.go:78`). The run-end tests count exactly one Audit warnings section (`runlevel_test.go:2176`).
- **The Master template's digest-field list includes `batch_gate`:** `TestMasterTemplate_QuotesBulletLists` (`template_test.go:466`). It is an existing contract test that holds the list to the Digest fields, not an assertion on static prose.
- **The refitted `dag` coefficients in `internal/batcher/template.yaml`:** none. These are config defaults, not code behaviour, and only a literal-echo test could pin them, so no finding.
- **Loosened checks:** none. `report_test.go` splits `if digest := distill(got)` into two assertions, and the `TestRenderBatchLists` expectations only gain lines.

**Findings**

1. **MEDIUM · design · `internal/websterengine/runlevel.go:1458-1462` (`appendRecordedSections`).**
   No test covers the run-end write of the "Batch gates red on unrelated failures" section to `summary.md`. This is the goal's "show it in the … run summary" path. Only the helper is tested in isolation, in `summary_test.go:101-122`. Evidence: the run-end tests in `runlevel_test.go:2176-2211` assert only `## Audit warnings`, and the grep for `Batch gates red` in the run-level tests found no match. The fix is a row in the existing run-level summary test (around `runlevel_test.go:2176`) whose state records a done batch with a failed gate and unrelated failures. It should assert that `summary.md` holds the section exactly once.
2. **LOW · design · `internal/runplan/digest.go:89` (the Waiting branch of `Distill`).**
   The NEEDS_PARENT branch now carries `BatchGate`, but no test row exercises it. Evidence: the `TestReport_RoundTrip` rows in `report_test.go:62-86` give `batch_gate` only to OK and FAILED reports. The fix is to add `BatchGate` to the existing NEEDS_PARENT round-trip row.

Tool calls:
1. Read `template_test.go:440-500` and grepped the webster, runplan and weaver tests for `Audit warnings`, `Batch gates red`, `appendRecorded` and `BatchGate`. The manifest had neither the body of the digest-field test nor the run-level tests of the summary sections.
