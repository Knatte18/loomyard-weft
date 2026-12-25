```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F4 change set.

**Findings**

1. **LOW**: `reportAfterMerge` in `internal/weaverengine/strand.go`, the new text "Keep the head_sha the report holds when you make no further commit".
   - "Further" only counts commits made after this re-prompt, so it misses commits made after the report was written.
   - Case: the session writes a `NEEDS_PARENT` or `FAILED` report, and the first arrival fails on tests. `batchGateWayForward` says "Fix every failure below, commit your fixes, and end your turn", which asks for no report rewrite. The session commits and leaves the report alone.
   - On the next arrival the gate merges the parent and passes, and the session keeps the stale `head_sha` as told.
   - `reconcileReportHead` then finds a non-merge commit between HEAD and that head, and fails the attempt ("only clean parent merges may sit between them").
   - The old wording, "the head_sha `git rev-parse HEAD` now prints", recorded this case.
   - The exposure is narrow. An `OK` report left stale the same way already failed before this change.

I found no other defect.
- **F2:** an unmerged parent under an `OK` or `FAILED` report now ends as needs-parent. A `NEEDS_PARENT` report is judged first, as before. Both callers pass the note, and every arrival clears it.
- **F4:** `ParseVerifyRun` takes test identities from the gate's failure report as well as from go test lines, so the new early return is not limited to plain go test output. No test covers it.
- **Tests:** the fixer broke the code under each new assertion (refused call, lint step, needs-parent verdict, shortage label), and each failed.

No throwaway repository was created.

Tool calls:
- Grep of `contracts/stencils/weaver/weaver-template-batch.md` for the report and `head_sha` rules, which my context did not hold.
- Read of `internal/runplan/verifyparse.go` (`ParseVerifyRun`) to see which failures count as tests; my context showed only its callers.
