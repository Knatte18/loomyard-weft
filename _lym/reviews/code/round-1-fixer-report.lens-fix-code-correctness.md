```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** checking the correctness of this round's fix change set, meaning the changed branches, their callers, and whether each added test fails with its defect in place.

**Findings**

1. **LOW**: `internal/websterengine/bracketflow_test.go`, step "a relative suspect path is read against a subdirectory pane cwd" (the `runplan.SuspectBlobs` call).
   - **Summary:** the blob half of the step passes `r.geom.PaneCwd` to `runplan.SuspectBlobs` itself, so it does not catch the engine recording blobs against the wrong directory.
   - **Evidence:** the only production caller is `batchfail.go:104`, `runplan.SuspectBlobs(orReal(in.Git), in.PaneCwd, in.WorktreeRoot, …)`. If that line, or a `failBatchInput` builder, passed the worktree root as `PaneCwd`, this step would still pass. F1's subject, the resolution inside `suspect.go`, is covered: the step failed when that resolution was broken.

I found nothing else wrong:

- **`StepFabricAccept` and the rewritten `batchFabricReferenceEvidence`:**
  - The branch order, read order and refusal words match the old code.
  - A nil batch yields zero facts and refuses before any dereference.
  - A failed `HeadSHA`, `IsAncestor` or `UncommittedPaths` call returns its error.
  - Every read sets its fact, so the loop ends.
  - Both callers keep the same signature.
- **The other changed tests:** the parent's two rounds of breaks showed them failing, and I see no path where they pass with the targeted defect in place.
- **The `TestPersistentPreRunE_BatcherSelection` move:** config, state and the verb now all resolve from the same pair location.
- **The new `webRig.git` helper:** it clashes with no other name.

Throwaway repositories created: none.

Tool calls:
- `grep` for `SuspectBlobs(` and `failBatch(` across the three packages, because my context did not show the production call site in `batchfail.go`.
