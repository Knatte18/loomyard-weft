# Gate fix reply

## Fixed

- `TestSessionScope_ReachesWrittenSettings/OpenLaunch` (`internal/shuttleengine/claudeengine/scope_test.go`):
  the test still asserted that no session's settings deny a tool,
  which commit efa01da16 and the decision record (rank 3) replaced by denying each `agents_off` type in every session but the orch's.
  The test now asserts the exact deny list from the shipped claude.yaml for the board session, and no permissions for the orch session.
  Its doc comment states the same.
  Commit 27ec0607c.

## Left

None.

`lym gate test --gate darn-write` passes: tier1 1285 passed, 0 failed; guard tier0 204 passed, 0 failed.
