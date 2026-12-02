```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun the set searches behind F1 and F3 (F2 has no set premise) and check the fix covers every member.

- **F1:** The same pattern, `fabriclayout.ArchiveTagName` as the expected tag name, appears in many other fabricengine integration tests. Examples are `onerepository_lifecycle_integration_test.go:204` and `remoteteardown_namespace_integration_test.go:23`. They are outside the diff, and the finding named only broadflows_test.go. The repo-wide search shows no remaining use in broadflows_test.go; the one at line 185 is now `wantArchiveTag`.
- **F3:** No other comment enumerates the locks that signal the hook. `export_test.go:1056` already names the group, and the other `lockWaitHook` comments in merge.go are generic.

Calls made:
1. `grep -rn "ArchiveTagName(" --include=*_test.go internal`: finds every test use of the formula under F1. My context had only the one site.
2. `grep` for `signals the wait`, `lockWaitHook` and `waits to acquire` in comments: finds sibling enumerations for F3. My context had only merge.go.
