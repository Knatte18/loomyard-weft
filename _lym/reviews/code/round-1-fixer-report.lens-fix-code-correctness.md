```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1, F3 and F5/F6 changes.

no findings

- `HeldCommitRead` matches the replaced branch for a successful read, a failed read of a pruned commit and a failed read of an existing commit. `commitExists` is still asked only after a failure, and the `fabricengine.Open` error path is unchanged.
- `TrackingTipRead` matches the replaced branch for a present ref, an absent ref and any other failure.
- The new rows for both rules failed against the pass-through stubs in the parent's gate run.
- In the F1 step, `deps.PullRequest` reads the Finalize status at call time and `skipsCheck` skips on it. The push stays on, no assertion changed, and the cleanup removes the status file before later steps.

No tool calls made, and no throwaway repository created.
