```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F10 proposal as carried out (guard row deleted, kept-reason assertion moved into `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag`).

no findings

- **Force difference:** the removed row ran unforced and the subtest runs forced, but `removalTaskBranch` sets no `Force` on the `ActionRefDelete`, so both reach the same branch-delete decision. The dirtiness refusals that `force` skips read uncommitted changes only.
- **Moved assertion:** the parent's red check showed it fails with the kept reason unfilled, which settles the point the review left unverified.
- **Compile and references:** the tier 1 run of `internal/fabricengine` passed after the edit. My search of the change description, `doc.go` and `destroy.go` found no reference to the removed row.

Tool calls: one grep of `_lym/landing/summary.md`, `internal/fabricengine/doc.go` and `internal/fabricengine/destroy.go` for the removed row's name, slug and "unlanded", because my context did not show whether anything referred to the row. I created no throwaway repositories.
