```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1/F2 change set for agreement with its surroundings.

No findings.

- The two reworded sentences (`internal/areaengine/doc.go:33-34` and `docs/overview.md:1071-1072`) now agree with each other.
- `internal/areaengine/restrict_linux.go:43` and `:75` say only that `Restrict` closes inherited descriptors that are not close-on-exec. That matches the new exception for the close-on-exec launcher socket.
- The same wording in `docs/research/README.md:314` and `docs/research/platform/landlock-trials-2026-12.md:11` makes no absolute claim.
- `doc.go:34` still says the launcher's standard streams are `/dev/null`, which is consistent with the reworded line above it.
- The test changes in `internal/areacli/area_test.go` use `resolvedCarried` in every comparison and in both error messages. Nothing still compares against the raw `carried` path.
- The unchanged `err` declarations in `area_test.go` should be fine: `resolvedCarried, err :=` reuses an `err` from the enclosing scope, since `resolvedCarried` is new. `go vet` passed on both packages.

Calls made:
1. `grep -rnE` for the descriptor-rule wording across `.go` and `.md` files. This was to find twin statements of the rule that my context did not show, such as `restrict_linux.go` comments and the research docs.

I created no throwaway repositories.
