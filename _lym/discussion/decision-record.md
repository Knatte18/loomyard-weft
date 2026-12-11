## Goal

```markdown
`internal/reedengine/overlay.go` `endSessionByNameVia`, which pair teardown calls, ends a session by name, lists the server and runs `kill-server` on an empty or failed listing. It takes no lock, so a sibling worktree booting its session at that moment loses it, and a transient listing error ends every live sibling. `internal/reedengine/tmuxconf.go` `endServerWithoutReedSessionLocked` runs under a boot (so under the hub server lock) but still treats any listing error as no session.

The reed-down-kills-shared-server fix (68aec13a6) gave `Down` the hub server lock (`acquireServerLock`, `reed-server.lock` in `Geometry.LogsDir`) and a listing rule in `endSessionAndEmptyServerLocked` (`internal/reedengine/serverlock.go`): an empty listing or an `IsNoServer` error ends the server; any other listing error scans the socket's processes with `socketProcesses`, ending the server only when none is found and leaving it up with a Warn on a found process or a failed scan. Apply the same lock and listing rule here: `EndSessionByName` has no Geometry, so its caller needs to hand it the hub logs dir or the lock path.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - server-lock-held-across-pane-reap-wait (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
