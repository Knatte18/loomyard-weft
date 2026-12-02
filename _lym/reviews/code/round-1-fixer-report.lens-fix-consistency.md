```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The twins are consistent with the change.
- `internal/loomcli/wiring.go:132-133` already commits the kept directory beside the usage directory, so the exempt list now matches the status-commit path set.
- The doc line added in `internal/preflight/preflight.go` fits the surrounding usage-directory sentence.
- The test comment and the `KeepLandingReport` row in `internal/preflight/preflight_integration_test.go` agree with the new member.
- `internal/loomcli/sharedbootstrap.go:203` commits only the usage directory, which is correct: the kept directory is empty at bootstrap.
- `internal/loomcli/driftwiring.go:395` was already ruled out by the review's Rejected section.

Calls made (1):
1. Read `sharedbootstrap.go:195-210`, `wiring.go:120-136` and `landingdeps.go:143-149` to check the sibling usage and kept path sets. My context did not hold these spans.

No throwaway repositories created.
