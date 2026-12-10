```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F4 change set.

no findings

- `holdWholeParentPush`: I walked these inputs: owner set with and without landings; no owner with landings; no owner and no landings with blockers. Each matches the removed branches. The `ParentOwner` and `RunOwner` error returns still come before the call.
- `landingAccounted`: it matches both removed inline skips for recorded, dropped and neither.
- `PlanSubjectFiles` and `IsTopLevelPlanFile`: the only production caller passes the predicate. The regexp and overview name are the same as before, and `journalNameOK` still rejects path separators first.
- Tests: the parent's red-check showed each changed test failing against a broken version of its code.

Tool calls:
- One repository-wide grep for callers of `loomcore.PlanOverviewFile`, `loomcore.PlanSubjectFiles` and `parentOwnedRefusal`, because my context held only a search of `internal/` made before the edits.

No throwaway repositories created.
