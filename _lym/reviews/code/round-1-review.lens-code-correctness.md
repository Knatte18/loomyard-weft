```yaml
lens: code-correctness
outcome: reported
```

Task: review this diff's correctness under the code-correctness lens.

**Each function or branch, the case I ran, and the result**

- **`validateReportFields` → `validateBatchGate`** (`internal/runplan/report.go:152`):
  - With `BatchGate` nil, it returns nil as before. Correct.
  - `batch_gate: {}` (result `""`) is refused as unrecognized. Correct.
  - `result: failed`, `unrelated: [" "]` is refused as an empty entry. Correct.
  - `result: passed` with one `unrelated` entry is refused. Correct.
  - `status: OK`, `result: failed` with no `unrelated` is refused. Correct.
  - `FAILED` or `NEEDS_PARENT` with `failed` and no `unrelated` is accepted. Correct by design.
  - The early `return validateBatchGate(...)` sits after every earlier check, so no earlier check is skipped. Correct.
- **`Distill`** (`internal/runplan/digest.go:84`): for OK, FAILED and NEEDS_PARENT, `BatchGate` carries the same pointer into the digest. Correct.
- **`Classify`** (`classify.go:38`): a report goes through `Distill` and carries the gate. Correct.
- **record-batch, OK report with failed gate and unrelated entries:**
  - Happy path: `Distill` puts the gate on the digest, then the batch is terminal and done. Correct.
  - When the same report is then failed by the secret-path check, `failCardNotDone`, or the amendment check, `failBatch` builds a new `Digest` with `Status`, `Reasons` and `Renames` but no `BatchGate` (`batchfail.go:150-155`). The red gate drops out of state. **Finding 1.**
- **record-batch, NEEDS_PARENT:** `recordWaiting` keeps the digest's gate. The later attempt's terminal digest then replaces it. This falls under finding 1.
- **`PersistRecoveryTerminal`** (`recoverbatch.go:858-859`): suppose an earlier attempt reported `FAILED` with a failed gate and named unrelated failures, or OK with unrelated failures and was then failed. The recovery then reports OK with a passed gate. `bs.Digest = digest` keeps only the recovery's gate. Renames from earlier attempts are merged (`mergeRenames(bs.EarlierRenames, …)`), but batch gates have no counterpart. **Finding 1.**
- **`digestSummaryLine`** (`beginbatch.go:177`):
  - Predecessor with a failed gate and two unrelated failures gives `… batch gate=failed unrelated=a; b`. Correct.
  - Passed or nil gate adds nothing. Correct.
  - Failed gate with empty `Unrelated`, which a FAILED or stuck predecessor can carry, renders `batch gate=failed unrelated=none`. The implementer stencil says the entry appears only for OK over a failed gate. **Finding 3.**
- **`batchGateText` / `progressDigestLines`** (`render.go:605-628`):
  - nil gives `not reported`, passed gives `passed`.
  - Failed with a multi-line entry is collapsed by `oneLine`. Correct.
  - Failed with no entries gives `failed; judged unrelated: none`. This only arises on a stuck batch; acceptable.
- **`oneLine`**: the local closure was removed and the package-level `oneLine` (`verifygate.go:792`) has the same body. Correct.
- **`unrelatedFailuresText`**: nil gives `none`. Correct.
- **`AppendBatchGateFailures`** (`summary.go:83`):
  - `st.Batches` nil or an entry missing: indexing a nil map returns nil and the loop skips it. Correct.
  - No qualifying batch: no-op, file unchanged. Correct.
  - A **stuck** batch (FAILED report, failed gate, unrelated entries) passes the filter. It is then listed under "left them to the plan-level gate", which is false for a stuck batch. That text is appended on a stuck outcome when `summary.md` exists. **Finding 2.**
- **`appendRecordedSections`** (`runlevel.go:1444`):
  - nil state: no-op.
  - Missing summary: no-op.
  - Stat error other than not-exist: returned wrapped. Correct.
  - Empty warnings: `AppendAuditWarnings` keeps its own `len == 0` guard (`summary.go:67`), so it is a no-op. Correct.
  - An audit-append error is returned before the gate section is appended. Correct.
  - A rerun of `finishMasterDone` on the same summary would append twice. That is unchanged from the audit-warnings behaviour before this diff, so it is not a new defect.

**Findings**

1. **MEDIUM, design:** a batch gate red on unrelated failures drops out of the recorded state when the attempt that reported it is later replaced.
   - Location: `internal/websterengine/batchfail.go:150`, `internal/websterengine/recoverbatch.go:859`.
   - Two paths lose it:
     - `failBatch` rebuilds the `Digest` without `BatchGate`.
     - `PersistRecoveryTerminal` overwrites the digest with the recovery attempt's own gate.
   - In both cases a misjudged or intermittent failure the first attempt named leaves no trace in the progress trail or `summary.md` once a later attempt passes. That is the exact failure the board entry's Part 2 describes.
   - Renames survive this through `EarlierRenames` and `mergeRenames`; batch gates have no counterpart.
   - Evidence: `batchfail.go:144-155`, `recoverbatch.go:858-859`, `recordbatch.go:612-628`.
2. **LOW, design:** the summary section lists stuck batches under text that misdescribes them.
   - Location: `internal/websterengine/summary.go:92-100`.
   - The filter keeps any digest with `Result == failed` and non-empty `Unrelated`, whatever `bs.Status` is.
   - A stuck batch's FAILED report can carry both, and `appendRecordedSections` runs on stuck outcomes too. Such a batch is then listed under "Each batch below … left them to the plan-level gate", which is false for a stuck batch.
   - Evidence: `summary.go:92`, `summary.go:100`, `runlevel.go:112-115`.
3. **NIT, consistency:** the next-fork previous-batch line renders a red gate whatever the predecessor's status.
   - Location: `internal/websterengine/beginbatch.go:177`.
   - It renders `batch gate=failed unrelated=none` for a predecessor whose failed gate lists nothing.
   - `webster-body-implementer.md:25` says the entry is present only when the predecessor reported OK over a failed gate.
   - Evidence: `beginbatch.go:177-178`, `webster-body-implementer.md:25`.

**Tool calls**

- Read `failBatch`'s digest construction (`batchfail.go`) and `PersistRecoveryTerminal` (`recoverbatch.go:732-870`). The manifest held only grep hits for both, not the code that rebuilds or overwrites the digest.
