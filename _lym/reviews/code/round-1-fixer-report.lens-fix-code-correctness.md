```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**LOW**: the changed log message in `lymnet/peerservice/discovery.go` (the `ErrStaleFeed` branch of `refresh`), "so discovery dials no peer of the tailnet", claims more than the code does.
- **Case:** the feed is stale, and the record holds a peer whose SSH destination is a tailnet host name, with no direct link.
- **What runs:** `refresh` calls `l.dialSSHPeers(false)` before it calls `d.Status`, so that peer of the tailnet is still dialled, over `ssh`.
- **Sibling wording:** the other changed sites (the `Run` comment, `peerservice/doc.go`, `docs/gate-farm.md`, `PATTERN-peer-join.md`) say "no peer of the status", which holds.

I found nothing else. The other code edits are comments only (`reedengine/doc.go`, `peerservice/doc.go`, the `Run` doc comment, `modelpin_test.go`). No signature or branch changed, and the fix added no test. The parent's search before the edit matched the old "dials no one" wording only in the three non-test sites, so no test asserts it.

Further tool calls: none.
