```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens on F2/F3, meaning whether the empty-common-directory fix covers every site that renders a target list.

No findings.

- **F2:** `renderTargetList` is the only place that builds the `N <noun> under <dir>` string. Every other `under %s` hit in the search is unrelated error text. The fix covers all callers because they all go through the one renderer: `tierrun.go:367`, `farmattempt.go:251`, `budget.go:265` and `292`, `tiers.go:204`, `cardtiers.go:148`, `only.go:117` and `161`, and `run.go:886`. The `run.go:886` caller is `tierSite`, which produced the trailing-`under` label the review described.
- **F3:** The doc comment sits on that one function, so no twin needs the same correction.

Tool calls (1 of 6):
1. `grep` for `renderTargetList`, `targets under` and ` under %s` across non-test Go files in `internal`, to list every caller and any second site that builds the "under" string. My context lacked a repo-wide search.

I created no throwaway repositories.
