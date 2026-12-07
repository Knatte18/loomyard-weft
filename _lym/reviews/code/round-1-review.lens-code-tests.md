```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

Per critical behaviour, the test that pins it:

- **A draft task in the named bundled-fixes project is released on its own while another member does not qualify** (`planReleases`, `internal/autonomyengine/release.go:65`): pinned by `TestModule_ReleasesTheDraftTasksAtFull`. It asserts `lone` is released while `slow` stays draft on the first tick (`release_test.go:125-130`), and that the release lines name `lone` and then `slow` as single releases (`release_test.go:147`). If the `task.Project == bundledFixes` clause were dropped, `lone` would wait for `slow`, and both assertions would fail.
- **Every other project keeps the all-members-together rule**: pinned by the same test's existing `proj` and `second` assertions (`release_test.go`, the "whole project still draft" check before line 125 and the `proj` entry in the want list at line 147). An empty or unmatched key leaves them unchanged.
- **An empty key releases nothing extra**: not critical. With `bundledFixes == ""` the new clause only repeats the existing `task.Project == ""` clause, so no break could land wrong code. Needs no test.
- **`moduleBoard` passes the loaded `BundledFixesProject` through to the release** (`internal/beamcli/dobbyautonomy.go:146-157`): no test decodes the key from board.yaml into `Config.BundledFixesProject`. `TestConfigTemplate_ResolvesToDefaults` checks only the resolved template document (`template_test.go:38`), not the struct's yaml tag. If this broke, bundled-fixes tasks would wait for their project as they did before this change, which is a missed release and no lost data or corrupted record. That makes it no finding.
- **The template row `{"bundled_fixes_project", ""}`** (`template_test.go:38`): a row in the existing table test, not a new narrow test, and it pins config the loader reads, not prose. No finding.

Narrow tests the diff adds: none. Both additions extend existing broad tests, as rows or assertions.

Findings: none.

Tool calls: none.
