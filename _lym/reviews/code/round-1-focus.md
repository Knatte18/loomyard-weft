---
round: 1
focus:
  - "internal/areaengine/area_test.go: does TestParseScope still cover every kind's scope name now that the Scope-built names are gone from TestScopeNames, and does it keep every assertion the old test held on the supervisor name?"
  - "internal/areaengine/area.go: the exported KindPane, KindRun, KindAttach and ScopeKind stay with the parser as the commit says; settle whether any of them is now reached by no main package and so trips the test-only-code check the task is fixing."
  - "Repo-wide: does any doc, spec or comment outside the diff still name areaengine.Scope or describe it as existing, where the rules ask docs to land in the same diff?"
---

The diff is small: it removes `Scope` and its `strconv` import, and folds the old table test into one `SupervisorScope` test.
