All failures are fixed, none left. `lym gate test --gate darn-write` exited 0 on the last commit.

## Reported: comment wrapping

Rewrapped or reworded every listed line in `battencli/accountpick.go`, `battencli/accountpick_integration_test.go`,
`loomrecipe/firstsession.go`, `shedrecipe/doc.go` and `shedrecipe/sessionrows.go`.

## Found once the tests ran

- `loomrecipe` `TestToldGeometryInvariant_AllowlistOnly`: added `internal/configreg` and `internal/shuttleengine`
  to the allowlist, each with its reason.
- `shedrecipe` `TestToldGeometryInvariant_AllowlistOnly`: added `internal/darnengine` the same way.
- `loomrecipe` `TestFirstSessionOf` (the darn and discussed tapestry rows): the temporary anchor held no config files,
  so reading `drift.enabled` failed. The test now writes each module's template there; its assertions are unchanged.

The allowlist entries are new dependencies of the writer's commit, not moved sites.
I added them because the allowlists exclude `internal/lymcwd` and take a genuine new dependency;
the two commits carry `Loosened-Check:` trailers.
