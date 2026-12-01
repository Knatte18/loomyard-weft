```yaml
lens: fix-proposal
outcome: reported
```

**Task:** challenge the reviewer's proposals that the fixer carried out as proposed (F3, F4, F5, F6, F7, F11, F12, F14, F15, F16, F17, F18, F19) and name what they break.

**1. MEDIUM — F2 and F4 fixed the dead-end text, but its sibling way forward still overpromises.**
- Changed text: `internal/websterengine/runlevel.go:1221` was reworded to name the clean worktree and the failed head. F4 and F12 made the re-check conditional on both.
- Unchanged sibling: `internal/websterengine/recordbatch.go:137`, the create-not-done way forward. It says `lym webster recover-batch %02d` "re-runs the done-check at HEAD without spending a recovery and skips that target". The comment at `recordbatch.go:108` repeats the claim.
- Case: after a parent drops the target, the worktree holds an untracked file, or HEAD moved by a non-merge commit. `RecheckFailedBatch` returns nil, nil, nil and the call goes on to a spawn. With recoveries spent it refuses as exhausted, which is the outcome F2's premise ("promises more than the re-check does") was about.
- Evidence: `recordbatch.go:137` is not in the diff. The same wording is in the CLI's `exhaustedRecoveryWayForward` path, so the most common refusal text names a route that the new `if dirty` return in `recheckbatch.go` can silently disable.

**2. LOW — F4's dirty skip is silent.**
- Changed text: the `dirty` branch in `RecheckFailedBatch` returns nil, nil, nil with no warning or reason.
- Case: a parent records the correct drop, runs recover-batch, and gets `recovery_exhausted` listing the old create-not-done reasons. Nothing says the re-check was skipped because the tree was dirty.
- Evidence: the exhausted message comes from `lastFailureClause`, which only prints `prior.Digest.Reasons`. The stale reasons are the very ones the drop was meant to clear.
- The CLI test needed a hand-written `.git/info/exclude` to get a clean tree, which shows how easily a plain worktree reads as dirty.

**3. LOW — F5 carries a failed attempt's signature changes forward, but the reset clearing is one-sided.**
- Changed text: `webstercli/reset.go` clears `EarlierSignatureChanges` and the digest's list on `--to batch-start`.
- Gap: `--to report-head` and `--to last-batch-head` can also drop commits an earlier attempt made. They keep the list, so a later batch is told to build against a signature whose commits are gone.
- Evidence: `reset_test.go` asserts that `last-batch-head` keeps the change. `report-head` has no such row.
- This is weak, because those two targets mostly keep the batch's commits.

No other proposal produced a case that breaks. Specifically:
- F12's reconcile call: `errors.As` into `headMismatchError` works, and a HEAD behind the failed head still ends as a mismatch.
- F14's block-scalar column rule: it matches YAML's rule for `- key: |` items.
- F15's `declared` and `built` additions: the stencil pin tests pass.
- F6's `batches[:idx-1]` slice: it is safe, because `idx > 0`.
- F6's `MergeSignatureChanges`: it does not alias, because `append(nil, x...)` allocates.

**Throwaway repositories created:** none.

**Further tool calls:** none. Every fact came from files and diffs already in context.
