```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind the review's set findings and check that the fixes cover every member. No fixes were left unchecked.

**Searches rerun:**
- **F9 (seam lists):** every site that names `RecordsChangedSince` now also names `RecordsCommitsSince` and `RecordsFileAt`. That covers `verify.go:95`, `entries_drift.go:187`, `entries_drift_test.go:50` and `:120` (new rows), `envkit.go:889`, `wire_seams_test.go:252`, and the `verify_test.go`/`judgesnapshot_test.go` fixtures, which already had both.
- **F12 (wording that names the flags):** the only text that lists the forms is `amendForms`, `driftcli/doc.go:52` and the `amend` verb's help text. All three name all four flags. The other "three forms" hits belong to unrelated packages.
- **F13 (readers of `SHA`):** no code reads `RecordsCommit.SHA`. `driftwiring.go:375` and `:380` read `SHA` on a `TrailerCommit`, a different type.
- **F5 (callers of `ReopenJudgeWindow` and its doc lines):** the only caller is `gotoresume.go:50`, which wraps the error with the goto's way forward. The doc at `doc.go:287` still agrees.
- **F1 (wording around `--accept`):** the halt's way forward (`verify.go:758`), the verb help (`driftcli/amend.go:43-56`) and the package doc (`driftcli/doc.go:52-53`) all say a path the guard named. That matches the new rule that the path must appear in the last halt. Nothing still mentions `acceptIntoJudgeSnapshot`.
- **F4 (wording in the halt text):** "restored or accepted since the last check" appears only at `verify.go:749`, and the fix changes it there.
- **F8 (readers of `ConfigReconcile`):** only the seam in `driftwiring.go` sets the flag, so the fix covers every member.

No findings.

Tool calls:
1. Grep for the seam name, the flag wording, `SHA` reads and `ReopenJudgeWindow` callers: my context only had the sites the review named, not the full list of members.
2. Grep for `--accept` and the "restored or accepted" wording across the code and docs: the doc and help texts outside the changed files weren't in my context.

I created no throwaway repositories.
