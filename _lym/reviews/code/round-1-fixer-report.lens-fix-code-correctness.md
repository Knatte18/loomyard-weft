```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set.

no findings

The changes to the Go files are comments only (F3, F4, F5), so no function, branch, signature or caller changed, and no test was added. The F3 comment's bound holds: `sampleSpacing` is one minute and `DriverBeatStale` is `3 * waitPollCeiling`, which the review gives as 90 seconds.

Tool calls: none.
