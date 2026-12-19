```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the two docs edits (F1, F2).

no findings

The change set is prose only: no code, signature or test changed. Both changed statements match tenter v0.13.1: under `network.access: proxy` with `local_tcp: allow`, the program binds and connects TCP on the `lo` of its own network namespace, the proxy's port included (`internal/contract/contract.go:43-44`, `internal/grants/sections.go:36`).

Tool calls:
- Read `internal/contract/contract.go:30-55` and grepped for `LocalTCPAllow` in the tenter v0.13.1 module: the context cited these lines only through the review.
