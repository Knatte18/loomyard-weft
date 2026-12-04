```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal of F1 (Choice A, the batch-verify seam plus a probe test) as carried out.

Findings: no findings.

Cases I built and what they showed:
- **Test level.** The fix tests `gateChainCommit` directly, where the review named `bisectBatch`. The review's concern was the probe branch in `gateChainCommit`, and the test and its red-check reach exactly that. `bisectBatch`'s own handling of a probe failure is unchanged and out of scope. That handling sets `failed = result` to the probe's result, so the culprit's failure record would carry only the probed tests' log. No test covers it, but the fix did not touch it and it is not a break that lands wrong code.
- **Seam breaking production.** `batchVerify` is nil in production, so `gate.verify` stays the real `verifytree.Verify`. Nothing else reads the field.
- **Import allowlist.** The `verifytree` import added to `finalize.go` is already in `landingshedAllowedImports` (`seam_enforcement_test.go`), and the package already imported it in `finalize_batch.go`. `TestToldGeometryInvariant_AllowlistOnly` stays green.
- **Test passing with the defect in place.** The parent's red-check broke `if repeated` into `if repeated || probed.Status == StatusPassed`. `ProbePasses` and `ProbePassesWholeFails` failed, which covers the "probe pass lands code no whole gate checked" case. The opposite break, ignoring a repeat, is caught by `ProbeFailsAgain`, since it asserts `calls == [probe.call]` and a failure reason. The parent did not run that second break, but its assertion fails by construction.
- **Rows depending on fake state.** `ProbePassesWholeFails` writes an empty log for the whole-gate failure, so `rerunTestFailure` finds no test runs and returns the result as it is. That is deterministic and gives no spurious rerun call.

Tool calls (1):
1. Bash: read the head of `internal/landingshed/seam_enforcement_test.go` and grepped it for `batchVerify`, to check that the new `verifytree` import and field do not break the import allowlist; my context lacked that file.

I created no throwaway repositories.
