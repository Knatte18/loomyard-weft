# Guard fix reply

## Fixed

- `cmd/lym.TestSpawnObservability_ProductionSpawnsAreLogged` flagged `internal/peerengine/ssh.go`.
  Commit 9c263e931 moved the ssh login builder (`farmSSHCommand`) out of `internal/gatecli`, which imports the logger, into `peerengine.SSHCommand`.
  Behaviour is unchanged: `SSHCommand` only builds the `exec.Cmd` and never starts it.
  Every caller starts the command and logs the spawn and its end: `gatecli/farmmachine.go`, `gatecli/farmssh.go` and `farmserve/link.go` through the senders `cmd/lym/farmownuser.go` builds.
  So I gave `internal/peerengine/ssh.go` a not-governed entry with a written reason in `spawnObservabilityAllowedSpawners`.
  I also widened the allowlist's doc comment so the not-governed kind covers a builder of an unstarted command.
  I left the product code unchanged.
  Commit: `fix: allow the unstarted ssh login builder in the spawn observability guard`.
  `lym gate test --gate darn-guards` passes (tier0 guard 95/95, tier1 guard 2/2), and `lym loom lint-comments` passes.

## Left

None.
