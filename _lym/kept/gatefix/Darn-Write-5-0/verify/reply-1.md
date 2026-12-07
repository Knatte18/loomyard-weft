## Fixed

- `internal/orchengine.TestSeamInvariants_AllowlistOnly`: removed the stale allowlist entries `beamsetting`, `driftengine`, `loomengine` and `stopclass`, which no production file imports.
  Committed as `fix: drop stale entries from orchengine's import allowlist`; `lym gate test ./internal/orchengine` passes.

## Left: not in the report, not caused by this fix

`lym gate test --gate darn-write` also reports these:

- `internal/shellguard` `TestRows_PatternsDenyAndAllow` (`rows_integration_test.go:597`): row `read-only-write` denies three `/dev/null` redirects the test expects it to allow (`cmd > /dev/null`, `cmd 2>/dev/null`, `cmd >/dev/null 2>&1`).
- `internal/beamcli`, failed outside any test: `tmuxkit` found a `lym loom pusher` process left running from `TestDobby_ReexecsOntoAReplacedBinary`.
