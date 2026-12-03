Fixed both wrapped-comment failures by splitting each at a sentence boundary:

- `internal/gatecli/farmdotnet_integration_linux_test.go`: the `cachedPackages` doc comment.
- `internal/gateslot/runlog.go`: the `SentDependencies` field comment.

`lym gate test --gate darn-write` passes (tier1 and tier0, no failures).
Nothing left unfixed.
