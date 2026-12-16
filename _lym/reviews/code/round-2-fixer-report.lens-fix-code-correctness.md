```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes (`DropRunRecord`, `removeRunRecord`, the `tearDownLeftover` wiring and the tests) for F1.

No findings.

Traced cases:
- **Halted review, record running at Run-Shed:** `tearDownLeftover` sets `Landed`, an empty `Verdict`, `RefuseWhenBusy` and `DropRunRecord`. After `RemovePair` succeeds, `Run` calls `removeRecord(slug, true)`. That finds the record, skips the cancelled-only guard, takes the status lock and removes the run directory. It commits when the records HEAD tracks the run, then spawns the push. `followUpOver` then finds no record and returns "", so there is no warning. The run leaves the dobby's list.
- **Every other request:** `DropRunRecord` is false, so the guard is the old `record.State != Cancelled` check. A running record stays and still produces the `BattenFollowUp` warning, so a landed review and an ordinary remove are unchanged.
- **Failure of the deletion:** `Run` sets the "its run record is not" warning and returns. The pair is already gone, so this is the same path as before.
- **Signature change:** the grep earlier in this session showed the only users of the old field and method were `Teardown.Run`, the export seam in `export_integration_test.go`, `removalseams_integration_test.go` and the `teardown_test.go` fake. All four are updated, and `go vet` over both packages compiled.
- **New tests:** the fixer's red-check showed each one failing with its code broken. The tier1 integration rows failed with "want true" and "want the batten record removed". The `TestTeardown_CallSequence` row failed on a missing `removeRecord` call and an unexpected warning.

Nothing outside the change set looked wrong. The unverified point in the review, whether origin's records branch keeps the child's blocked status, is outside this fix.

Further tool calls: none, since my context already held every file I needed.
