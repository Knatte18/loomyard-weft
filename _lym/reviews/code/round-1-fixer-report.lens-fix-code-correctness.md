```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code changed by the F1–F5 fix (lens `fix-code-correctness`).

no findings

- **F1:** `approvedAbove(project.Slug)` leaves out the project itself. It applies the same `UsedUpLimits` test as `StartRefusal`, done ancestors included.
- **F2:** `taskRunsUnder` runs only after the project is known to be approved, so `under` can match its tasks at any depth. Done and unstarted tasks fail `IsRunStatus`.
- **Callers:** every `goalViewOf` caller shown in the parent's search passes `Goals`.
- **Tests:** the fix added none, so none needed a check against the defect.

I made no further tool calls and created no throwaway repository.
