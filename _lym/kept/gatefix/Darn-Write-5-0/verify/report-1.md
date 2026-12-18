The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/beam-to-root-driven/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/beamcli.TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove:
internal/beamcli/rootdrive_integration_test.go:88: lym beam root-drive b exit = 1; want 0; output:
{"error":"lym beam root-drive: no reed session; run \"lym reed up\"; way forward: fix the cause it names, then run `lym beam root-drive b` again; the beam stays self-driven until then, and `lym beam start b` brings it back up","ok":false,"result":{"slug":"b","stopped":{"worktree":"b","orch_remov...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
