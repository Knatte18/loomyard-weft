```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the sentences this round's fixer added or rewrote in plan cards 3 and 4, against HEAD.

no findings

The claims checked and held:
- **Card 3:** `refusedStart` marks `RefusalOperatorApproval` and wraps with `%w` (`internal/shuttleengine/tenter.go:262-263`). The injected opaque error therefore stays matchable and its text stays in the message.
- **Card 4:** `configengine.Set` writes the default layer under `Dirs.Board` and requires that directory's base dir (`internal/configengine/set.go:27-37`, `63-70`). `gateslot.ConfigSpec` and `gateslot.ScoperKey` exist, and the package's own test writes its config the same way (`internal/gateslot/config_test.go:47`).

Tool calls:
- One `sed`/`grep` over `internal/configengine/set.go` and `gateslot.ConfigSpec`: my context held only signatures and grep hits, not `layerPath` or `Set`'s body.
