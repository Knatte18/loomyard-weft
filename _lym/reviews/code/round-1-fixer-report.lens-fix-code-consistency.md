```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 change set.

Findings whose set I left unchecked: none.

No findings.
- `HubName` has one production writer, `DobbyGeometry`, and one reader, the `budgetSource` construction in `tenterbudget.go`.
- The only assertion on the alert's hub name is `attribution` in `tenterbudget_test.go`, and it agrees with the harness's `HubName`.
- The search turned up no other site that prints this hub name or derives it from `HubRoot`.
- Outside my findings: `lymcwd` already fills `Location.RepoName` with the suffix-trimmed hub directory name (`lymcwd.go:107,258`), so `prime.RepoName` could have supplied `HubName`. The explicit trim is correct, so I don't count this as a finding.

Tool calls:
- One grep over `internal`, `cmd` and `docs` for sites that name or derive the hub name. My context held only part of that set.
