```yaml
lens: fix-proposal
outcome: reported
```

**Task:** challenge the proposals behind F1 and F2, both fixed as proposed.

**LOW: the F2 move leaves "a failed step ends the test" false.**
- **Changed text:** the `t.Run("CloneResetCountsOnlyTheEditorFilesTheBuilderDoesNotName", …)` call, now the first step of `TestFabricVerbsRegenerateTheWorkspaceFiles` in `internal/ideengine/workspacefile_integration_test.go`, and "its first step" in `_lym/landing/summary.md`.
- **Evidence:** the test's doc comment still says "Each step builds on the hub the steps before it left, so a failed step ends the test." The first step is now a bare `t.Run` whose result is ignored, and it builds on its own hub.
- **Same claim in the summary:** its Design decisions section says "The steps of each flow build on one another, so a failed step ends its flow rather than running later steps on an unknown state." The clone check is listed there as a step of that flow.
- **What would fix it:** limit both sentences to the steps on the shared hub. The reviewer's proposal changed only the "A last step covers" line and the summary's ordinal.

I found no breakage from ungating `RepoRootAnchor` or renaming the tracked-skip step. `SubdirectoryAnchor` builds its own hub and restores the launcher and builder itself. The clone check's two builder cleanups restore the outer builder before the gated steps run.

No further tool calls, and no throwaway repositories.
