The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-ssh-entry-link/.lym/verify/verify-14.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestSpawnObservability_ProductionSpawnsAreLogged:
cmd/lym/spawnobservability_test.go:142: `PATTERN-child-processes` violated:
internal/peerengine/ssh.go: contains a real exec.Command/exec.CommandContext call but does not import internal/logger — import it and log the spawn, or add a spawnObservabilityAllowedSpawners entry in cmd/lym/spawnobservability_test.go with a reason

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
