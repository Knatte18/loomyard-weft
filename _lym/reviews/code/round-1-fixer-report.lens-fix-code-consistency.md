```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

**Unchecked set:** none. F2 and F3 are single-site header edits with no set to check.

**F1** (a template copy taken after `InstallReplay`):
- A second search, `grep -B4 CopyRegistered` filtered for `InstallReplay`, finds no `CopyRegistered` anywhere in `internal/**/*_test.go` with an `InstallReplay` within the four lines before it. The fix covers every member, beamcli, boardengine and battencli included.
- The `InstallReplay`-then-copy pairs that remain use `CopyHub`, not a registered template, so they sit outside the finding's premise. They are:
  - beamcli: `deps_integration_test.go:35` and `:201`, `dobbyintake`, `dobbyleftover`, `dobbydeps:947`
  - boardengine: `boltreplay_integration_test.go:93`
  - other packages: shedengine, fabriccli, adoptcli and reedcli
- The boardengine `originreconcile_integration_test.go:178` parent install is also left as it was. The review did not name it, and its subtests copy through `newReconcileHub`, which uses `CopyHub`.

**Calls made:**
1. `grep -A3 "boardkit.InstallReplay"` over `internal/*_test.go`, filtered for copy calls. My context lacked the repo-wide set of install-then-copy pairs.
2. `grep -B4 CopyRegistered` filtered for `InstallReplay`. My context lacked whether any `CopyRegistered` site still follows an install.

No throwaway repositories created.
