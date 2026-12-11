verdict: fixed

## Parent changes

- 80bd8b181 runs the repository-wide guards, `TestShuttleStop_RemoveStrandOnlyInAllowedPackages` among them, after Darn-Write; no conflict with the record, but the guard now sees `internal/strandbroker/handlereffects.go:70`, the `end` D3 asks for ("through shuttle's stop ... removing it as teardown does"), which calls `RemoveStrand` after `StopStrand`. Fixed by an allowlist entry, see Fixes.
- e7648c29b adds the `TurnReply` post tag to creel's protocol, `dispatch` and the Go client; it touches only the post verb and leaves the broker verbs and seam of D1 as they are. No conflict.
- 95500fd99 keys a tented session's temp directory to an owner path in shuttle's tenter starts, revivals and code-run confinement; brokered launches and `replay` still go through shuttle's tenter wrap and `RevivalWrap` (D3, D5). No conflict.
- a422ff0cf ships lym's agent tenter policy; it changes what a tent may reach, not the broker's placement or scope rules (D2, D4). No conflict.
- The beamcli dobby changes (Slack program posts, the single upkeep gate call) leave `primeTick`'s tenting-gated creel start (D1) in place. No conflict.
- 07c42b4ba, 0e2c54489, c6d2abb3f, aab74a8da, b650d953c, 4dc41fadd, 819484ffb, 4636f98ef and e9bbbbcf2 touch git confinement, landing and Finalize, Bolt realign, kwinplace, farmlisten tests, flaky-test fixes, loom recipes and board replay; none touches a decision of the record. No conflict.

## Fixes

- c6ebdc3a9 adds `internal/strandbroker/` to `removeStrandAllowlist` in `cmd/lym/removestrand_test.go` with its reason, and names the exemption in `pattern/PATTERN-shuttle-provider-seam.md`'s Shuttle stop section. The broker's `end` stops the strand through shuttle's stop verb first, so the run's record is settled before it removes a strand the stop left listed, such as one whose identity record binds no pane. The commit carries a `Loosened-Check` line. `TestShuttleStop_RemoveStrandOnlyInAllowedPackages` and `./internal/pattern` pass at tier 0.
