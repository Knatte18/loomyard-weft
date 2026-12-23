```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed.

**LOW: the F5 change to `runBatch` in `internal/weaverengine/run.go` has an unfixed twin in `resumeAttempt` in `internal/weaverengine/resume.go`.**
On a resumed attempt that committed a secret file and whose strand also fails to stop, the stuck reason still names only the failed stop.
`resumeAttempt` does `_, stopErr, err := settleAttempt(...)` and then `return stopErr.Error(), nil`, so it discards `out.Outcome` and `out.Cause`.
The parent learns of the secret one call later, when `judgeOpenBatch` reads the `secret_file` outcome. That is the delay F5 describes.
The same path also drops a needs-parent cause, which it did before this fix.

I found no other wrong result, broken caller or test that passes with its defect in place.

Tool calls:
- `grep` for `stopReason` and `truncateCause` in `run.go`: my context stopped before those functions, and I needed them to see whether the joined cause survives clipping.
