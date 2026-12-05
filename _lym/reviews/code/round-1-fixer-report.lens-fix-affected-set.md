```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F2:** `flatProfile` has one caller, at `internal/runprofile/reinterpret.go:78`, and the fix updated it to the new two-value signature. The grep found no other caller.
- **F3:** a grep for the stale phrasing ("a hub a killed clone left") finds no other site in `internal`.
- **F1:** a single test row, so there is no set to check.

Unchecked: nothing.

Tool calls:
1. One `grep` for `flatProfile(` callers and the stale "killed clone" wording; my context held the edited files but not the repo-wide caller set.

No throwaway repositories created.
