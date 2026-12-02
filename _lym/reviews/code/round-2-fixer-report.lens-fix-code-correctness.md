```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

- **`ensureSession`, first start:** `r.name` is the producer's name, which `NewSamplerSession` receives as `row.Name` (`entries_samplersession.go:55`). So `spec.RowName` is the row name before `StartSession`, on a first start and on a resume. The line sits after `Spec()` returns and its error branch, so a failed `Spec()` never reaches it. A `StartSession` failure returns before any use of the field, so nothing else changes.
- **Callers:** no signature changed. `execute`, `refuseDirtyDone` and `wake` all go through `ensureSession`, so every start carries the row name. A strand that is still live skips the start path and needs no spec.
- **Spec seam:** the `Spec` seam and `samplerengine.SessionSpec` are untouched. Overwriting `RowName` is safe, since `SessionSpec` sets none.
- **Test:** the "first entry starts one session and records it" row asserts `rowNames == [NameSamplerSession]`. The fake appends `spec.RowName` once per `StartSession`, and that row starts exactly one session. The fixer's red-check showed this row failing with `[""]` when the line was removed. It passed again once the line was restored.
- **Parallelism:** `rowNames` is appended under the fake's mutex, and the test reads it after `Call` returns. Parallel runs are not affected.

Tool calls: 1 grep of `entries_samplersession.go` and `samplerengine`, to confirm that the production `r.name` is the row name; my context held only the review's claim about it.
