```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes with a concrete input.

**Cases run**

1. **`recordedRenames`, prior nil (first recovery with no record):** returns nil, and the record's `EarlierRenames` is omitted from JSON. Correct.
2. **`recordedRenames`, prior a dead recovery (Digest dead, `Renames` nil, `EarlierRenames=[A→B]`):** returns `[A→B]`. Correct: a dead recovery has no report, so the pass applied nothing new.
3. **`recordedRenames`, prior waiting (`recordWaiting` kept `EarlierRenames` in place, waiting digest `[X→Y]`):** returns `EarlierRenames` and leaves out `X→Y`. Correct: the waiting path runs no pass (`recoverbatch.go:752`, `recordbatch.go:572`).
4. **`recordedRenames`, prior a stuck fork (Digest stuck `[A→B]`, `EarlierRenames` nil):** returns `[A→B]`. Correct: record-batch runs the pass on a FAILED report with `report.Renames` (`recordbatch.go:582`).
5. **`recordedRenames`, prior a stuck recovery whose digest was already merged (`EarlierRenames=[F]`, `Digest.Renames=[F,S]`):** `mergeRenames([F],[F,S])` drops F as listed later and returns `[F,S]`. Nothing is duplicated. Correct.
6. **`recordedRenames`, prior a failed digest (from `failBatch`) with `Renames` nil:** returns `EarlierRenames` alone. Correct only when the failed attempt ran no pass. Wrong on the amendment failure path; see finding 1.
7. **`mergeRenames(nil, nil)`:** returns nil. **`mergeRenames(nil, [X])`:** returns a fresh copy of `[X]`, sharing no backing array with `later`. Correct.
8. **`mergeRenames([A→B],[A→C])`:** returns `[A→C]`. This matches the template's "listed once, as the later one renamed it" and the board entry's "whose Old is not already listed". Correct by the stated contract.
9. **`mergeRenames([A→B],[B→C])`:** returns `[A→B, B→C]`, the chain the pass applied. Correct.
10. **`mergeRenames([A→B],[B→A])` (a revert):** returns both entries. That is accurate history. Correct.
11. **`mergeRenames([A→B, A→C], [])` (an old glyph twice in one list):** returns both entries. A duplicate inside one report is the report's own, and the diff leaves it alone. Not a defect.
12. **`PersistRecoveryTerminal`, done path:** the pass gets only the recovery's own `digest.Renames` (`:805`), and the merge runs after it (`:857`). Earlier renames are not applied twice. Correct.
13. **`PersistRecoveryTerminal`, the pass fails with a non-`ErrCardNotDone` error, or `BatchDepartures` fails:** it returns before the merge. `bs` is untouched and non-terminal, and `EarlierRenames` is kept for the attach and re-persist. Correct.
14. **`PersistRecoveryTerminal`, suspect-path failure and `failCardNotDone`:** both run before drift detection rewrites any card (`postbatch.go:312`, `:328`, `:418` return before `:453`). The failed digest has no renames, and none were applied. `EarlierRenames` stays on `bs` because `failBatch` mutates in place (`batchfail.go:139-146`). Correct.
15. **`PersistRecoveryTerminal`, amendment failure (`:830`):** reached only after `PostBatchChecks` succeeded. Drift detection had already rewritten the later cards with this recovery's `digest.Renames` (`postbatch.go:453`, comment at `:454`). `failBatch` then writes a digest with no `Renames` (`batchfail.go:141-146`), so this attempt's applied renames are on neither the digest nor `EarlierRenames`. The next spawn's `recordedRenames` returns `EarlierRenames` without them. Wrong; finding 1.
16. **`recordbatch.go:609` fork amendment failure:** the same sequence. The fork's applied renames are lost to every later recovery's digest. Wrong; finding 1.
17. **`recoverSpawn` error before the return:** the prior record is not replaced (`recoverbatch.go:641-648`), so its `EarlierRenames` and digest survive. Correct.

**Findings**

1. **MEDIUM, design.** `internal/websterengine/recoverbatch.go:451` (`recordedRenames`), together with the failed paths that run after the pass at `recoverbatch.go:830` and `recordbatch.go:609`.
   - **Summary:** an attempt failed for an amendment after `PostBatchChecks` succeeded has already had its renames applied to the later cards by drift detection. `failBatch` writes a failed digest with no renames, and nothing moves them into `EarlierRenames`, so every later recovery's persisted digest omits them. That contradicts the template's "the renames are every rename its attempts recorded" and the summary's claim that the record keeps them through a failure.
   - **Evidence:** `internal/runplan/postbatch.go:453-462` (drift rewrite before return), `internal/websterengine/batchfail.go:141-146` (failed digest without `Renames`), `internal/websterengine/recoverbatch.go:455-458` (failed digest's empty `Renames` merged), `contracts/stencils/webster/webster-template-master.md:73`.
   - **Fix direction:** fold the attempt's reported renames into `bs.EarlierRenames` on any failure reached after the pass, or have `failBatch` keep them on the failed digest for `recordedRenames` to read.

Tool calls: none; the inherited context held every definition and call site these cases needed.
