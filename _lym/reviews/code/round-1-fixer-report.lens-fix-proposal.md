```yaml
lens: fix-proposal
outcome: reported
```

**Findings**

1. **MEDIUM** — `internal/landingshed/finalize.go` `runFixer`, early `return nil` via `landedWhilePreVerifying`, plus `preVerify`'s `return nil, true`.
   - **Summary:** the overtaken path leaves the failed pre-verify's landing failure record on disk after the run lands.
   - **Evidence:** the pre-verify's failing verify writes the record through `verifygate.go`.
   - Only `clearFailure` removes it, and that runs only after a passing gate or a fixed end (`finalize.go:1328`, `:1450`). The new early return skips both.
   - The later path (`landHeld` → `pushParent` → Done) runs no gate, and `RemoveLandingFailure` has no caller there (grep shows only `verifygate.go:162`).
   - A Done run therefore keeps a failure record for a gate that no longer judges anything. Other rows assert that this record is gone after Done (`requireLanded`).
   - The new test row skips `requireLanded`, so nothing catches it.
   - **Fix:** call `fz.gate.clearFailure()` on the overtaken path, and assert the record is absent in that row.

2. **LOW** — `finalize.go` `Call`, `if !front && fz.preVerified.taskHead == ""` (F6).
   - **Summary:** a pre-verify that stood when the gather wait was skipped can be outrun by the parent before the locked pass, so the run then leads a batch without ever having waited for batch-mates.
   - **Evidence:** `preVerifiedStands` is re-checked only in `landUnderLock` (`finalize.go:645`). The code comment states this trade-off.
   - This is a bounded loss of batching, not a wrong landing, but the fix does not mention it in the docs.

No problems found in F2, F3, F4 or F5. The F1 loop risk is bounded: after the overtaken pass, `preVerifyTip` skips an entry that is landed at the unchanged head, so the second `preVerify` neither gates nor loops.

**Tool calls**
- `grep clearFailure/RemoveLandingFailure` in `internal/landingshed`: to see whether the failure record is cleared on the overtaken path; my context lacked the gate helpers.
- `grep RemoveLandingFailure` across `internal`: to confirm no other caller removes the record at Done.

No throwaway repositories were created.
