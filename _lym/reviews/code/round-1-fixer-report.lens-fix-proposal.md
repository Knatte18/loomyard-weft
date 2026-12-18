```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- **F1:** I looked for a subtest that reads the replay before its own install. I found none. Every moved `boardkit.InstallReplay(t)` sits right after its subtest's `CopyRegistered`, `CopyHub` or `newReconcileHub` call. The install is once-only and process-wide, so installing it in each parallel subtest instead of the parent changes nothing about when the replayers are registered.
- **F2 and F3:** I found no case where either header change is wrong. The F3 header was rewritten as two sentences to pass the comment lint.

Out of scope: other tests still install before a `CopyHub` of a plain shape, for example `internal/beamcli/deps_integration_test.go:35`, `:201` and `internal/fabriccli/cleanupremove_integration_test.go:108`. The diff did not touch these sites, and none of them copies a registered template. The review did not list them.

Calls made (1):
1. `grep` for `boardkit.InstallReplay(t)` followed by a copy call across `internal`, to see which install-before-copy sites remain beyond the review's list. My context did not show the other packages.

I created no throwaway repositories.
