```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set (the `batchVerify` seam on `Finalize`, the `gateChainCommit` override and the new test) for agreement with its surroundings.

No findings.

Checks that came out clean:
- **Import allowlist:** `finalize.go` now imports `verifytree`, which is already in `landingshedAllowedImports`, so the allowlist test still holds.
- **Production use:** `batchVerify` has no other reader or writer. `newBatchGate` has a single caller, `gateChainCommit`, so no sibling gate construction was missed.
- **Seam shape:** the field's signature matches `verifyGate.verify`, and its doc comment follows the style of the sibling in-package seam on `verifyGate`.
- **Test file header:** it already says the file covers the batch gate's result and the bisection, so the new test fits it without an edit.

Out-of-scope note: `bisectBatch` itself is still not driven by any test. The new test drives `gateChainCommit`, which is where the review located the untested branch.

Tool calls made (2):
1. Read `seam_enforcement_test.go` and grepped for `batchVerify` and `newBatchGate`, because my context lacked the import allowlist and other users of those symbols.
2. No second call; the rest came from the context I inherited.

No throwaway repositories created.
