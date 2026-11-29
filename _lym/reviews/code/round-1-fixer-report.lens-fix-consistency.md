```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix commit `25acc4ccd` and the summary edits.

**LOW**: `internal/sheddriver/stopidentity.go:221`, the `closeStop` doc, which the fix did not update.
- **Summary:** F6 corrected when the open stop is closed in the `run` comment and in `doc.go`, but left this twin as it was.
- **Evidence:** the doc reads "closeStop closes the record's open stop before the driver steps the run, so the step's stop opens a new identity." For a step handed an arbiter attempt, `run` calls `d.closeStop()` after `d.deps.Step` returns, under `if attempt != "" && !attemptRefused`. The rewritten comment at `drive.go:319` says the same: "closes the open stop after the step unless the step refused the attempt".

I found no other disagreement in the comments, `doc.go`, test docs or `_lym/landing/summary.md` that the change touches.

Tool calls:
- One `grep` over `internal`, `pattern`, `contracts` and `docs` for arbiter-attempt, unreadable-record, close-before-step and old test-name wording. My context did not show whether twins existed outside the files already read.
