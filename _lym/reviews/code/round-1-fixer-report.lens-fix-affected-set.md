```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of the sets the review's findings name (F5, F6, F7, F15, F4/F12).

Findings:

- **LOW** — `contracts/stencils/webster/webster-template-master.md:137` (the `signature_changes` digest-field text, which the fix left unchanged).
  - The `renames` line one row above says a terminal `recover-batch` digest lists every earlier attempt's renames. The `signature_changes` line says nothing of earlier attempts.
  - F5 now merges earlier attempts' changes into done, stuck and dead digests and into `record-batch` digests of a re-begun fork. Master reads this field list, so it is stale in a way a reader would notice.
  - Evidence: `recoverbatch.go:899`, `recordbatch.go:664` and `recheckbatch.go:119` all merge `EarlierSignatureChanges`. The master stencil is not in the fixer's change set.

Sets checked, with no gap found:

- **F5, the writers of `EarlierRenames`:** every site that sets or merges `EarlierRenames` has a `EarlierSignatureChanges` counterpart. Those sites are `recoverSpawn`, the begin-batch re-begin, `PersistRecoveryTerminal`, `RecheckFailedBatch` and `RecordBatch`. The `failBatch` and reset sites are also covered. Weaver also merges at `record.go:123,203` and `resume.go:510`.
- **F15, the stencils that tell the agent to quote free text:** the Webster implementer and Weaver batch stencils both have the extended sentence. The master template has no such sentence.
- **F6:** `predecessorDigestLine` is the one caller of `digestSummaryLine`. No other renderer of the predecessor line exists in the grep.

Not checked: whether the master template's progress lines need to say that signature changes are merged across attempts, since I did not read `render.go` for that.

Tool calls:
1. Grepped `EarlierRenames`, `EarlierSignatureChanges` and the merge helpers in non-test Go, and listed files mentioning `signature_changes` or the quoting sentence. My context lacked a whole-tree writer set.
2. Read `webster-template-master.md` lines 135-139 and grepped it for re-check wording. My context lacked the master stencil.

No throwaway repositories were created.
