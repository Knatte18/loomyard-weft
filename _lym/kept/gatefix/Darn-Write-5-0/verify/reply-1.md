# Gate fix

Both listed failures are fixed and committed.

- `TestToldGeometryInvariant_AllowlistOnly`: added `internal/autorunfiles` and `internal/state` to the allowlist.
  Both are new dependencies of `internal/landingshed/autorun.go`, and neither imports `lymcwd` in its own source.
- `TestWire_EverySeamFilled`: listed `Landing.AutorunApproval` in `intentionallyNil`, with the same reason as the other landing seams.

Each widens an existing check, recorded as a `Loosened-Check:` trailer on the first fix commit.

`lym gate test --gate darn-write` passed.
After it, a second commit removed a comment from the allowlist; `lym gate test ./internal/landingshed` and `lym loom lint-comments` passed on that.
