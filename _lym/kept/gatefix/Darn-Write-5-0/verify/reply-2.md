Fixed both listed failures in one `fix:` commit. `lym gate test --gate darn-guards` and `--gate darn-write` both exit 0.

- `TestNetworkModule_EachConcernHasItsOwner`: removed the stale `farmserve/entry.go` allowlist entry, since that file no longer encodes JSON.
- `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`: removed `farmserve/dial.go`, `farmserve/handoff.go`, `farmserve/link.go` and `farmlisten/forward.go`, which the farm change deleted.
  Also added `farmserve/farmsocket.go`, which holds the server's new accept loop, so the guard scans it.

Left nothing.
`lym loom lint-comments` was not run: the fix changes list entries only.
